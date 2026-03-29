<script setup>
import { ref, computed, onMounted } from "vue";
import { createClient } from "@supabase/supabase-js";
import { useRouter } from "vue-router";

const supabaseUrl = "https://uvzsspviybmxcwyffpkh.supabase.co";
const supabaseAnonKey =
    "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZ" +
    "SIsInJlZiI6InV2enNzcHZpeWJteGN3eWZmcGtoIiwicm9sZSI6ImFub24i" +
    "LCJpYXQiOjE3NzQ2NDc2OTQsImV4cCI6MjA5MDIyMzY5NH0.fdXoza3nO" +
    "W7NXNSFJi0aVgf1ZX6hMoKfQ0oiysftUdc";
const supabase = createClient(supabaseUrl, supabaseAnonKey);

const router = useRouter();

// --- Session ---
const session      = ref(null);
const userEmail    = ref("");
const userUsername = ref("");

function getSession() {
    try { return JSON.parse(localStorage.getItem("radianti_session") || "null"); }
    catch { return null; }
}

// --- Tab state ---
// "announcements" | "request-messages"
const activeTab = ref("announcements");

// --- Announcements ---
const announcements    = ref([]);
const announcementsLoading = ref(false);
const announcementsError   = ref(null);

async function fetchAnnouncements() {
    announcementsLoading.value = true;
    announcementsError.value   = null;

    const { data, error } = await supabase
        .from("announcements")
        .select("*")
        .order("created_at", { ascending: false });

    if (error) {
        announcementsError.value = error;
        announcements.value = [];
    } else {
        announcements.value = data || [];
    }
    announcementsLoading.value = false;
}

// --- Request messages ---
// Messages are stored on the contacts rows themselves (notes / comments)
// but we also query a `messages` table keyed by contact_id + recipient_email
const requestMessages  = ref([]);
const messagesLoading  = ref(false);
const messagesError    = ref(null);

// Group messages by their parent contact
const groupedMessages = computed(() => {
    const map = {};
    for (const msg of requestMessages.value) {
        const key = msg.contact_id ?? msg.id;
        if (!map[key]) {
            map[key] = {
                contactId:   key,
                companyName: msg.company_name || msg.contact_name || `Request #${key}`,
                category:    msg.category || "",
                messages:    [],
            };
        }
        map[key].messages.push(msg);
    }
    return Object.values(map);
});

async function fetchRequestMessages() {
    if (!userEmail.value) return;
    messagesLoading.value = true;
    messagesError.value   = null;

    // Try a `messages` table first; fall back gracefully if it doesn't exist
    const { data, error } = await supabase
        .from("messages")
        .select("*")
        .ilike("recipient_email", userEmail.value)
        .order("created_at", { ascending: false });

    if (error) {
        // Table may not exist yet — show empty state instead of crashing
        messagesError.value = null;
        requestMessages.value = [];
    } else {
        requestMessages.value = data || [];
    }
    messagesLoading.value = false;
}

// --- Helpers ---
function formatDate(val) {
    if (!val) return "";
    const d = new Date(val);
    return Number.isNaN(d.getTime())
        ? val
        : d.toLocaleDateString("en-GB", { day: "numeric", month: "short", year: "numeric" });
}

function formatTime(val) {
    if (!val) return "";
    const d = new Date(val);
    return Number.isNaN(d.getTime())
        ? ""
        : d.toLocaleTimeString("en-GB", { hour: "2-digit", minute: "2-digit" });
}

const toDisplayName = (key) =>
    (key || "").replace(/_/g, " ").replace(/\b\w/g, (m) => m.toUpperCase());

// Announcement priority colours (mirrors status-pill palette)
const priorityColors = {
    high:   "#ef4444",
    medium: "#f59e0b",
    low:    "#0fefaa",
    info:   "#11ede2",
};
function getPriorityColor(p) {
    return priorityColors[(p || "info").toLowerCase()] ?? "#11ede2";
}

// Expanded announcements
const expandedAnnouncementId = ref(null);
function toggleAnnouncement(id) {
    expandedAnnouncementId.value = expandedAnnouncementId.value === id ? null : id;
}

// Expanded message threads
const expandedThreadId = ref(null);
function toggleThread(id) {
    expandedThreadId.value = expandedThreadId.value === id ? null : id;
}

function refresh() {
    if (activeTab.value === "announcements") fetchAnnouncements();
    else fetchRequestMessages();
}

onMounted(() => {
    const s = getSession();
    if (!s || s.role !== "user") {
        router.push("/");
        return;
    }
    session.value      = s;
    userEmail.value    = s.email    || "";
    userUsername.value = s.username || "";

    fetchAnnouncements();
    fetchRequestMessages();
});
</script>

<template>
    <div class="page-wrapper">
        <div class="bg-circle"></div>

        <div class="panel-content">
            <!-- Header -->
            <div class="panel-header">
                <RouterLink to="/" class="back-link">← Home</RouterLink>
                <h1 class="panel-title">Messages</h1>
                <p class="panel-subtitle" v-if="userUsername">
                    Logged in as <strong>{{ userUsername }}</strong>
                    <span v-if="userEmail"> · {{ userEmail }}</span>
                </p>
            </div>

            <!-- Dropdown + Refresh row -->
            <div class="top-actions">
                <!-- Custom dropdown -->
                <div class="dropdown-wrap">
                    <select class="tab-dropdown" v-model="activeTab" @change="refresh">
                        <option value="announcements">📢 Announcements</option>
                        <option value="request-messages">💬 Request Messages</option>
                    </select>
                    <span class="dropdown-caret">▾</span>
                </div>

                <button
                    class="action-btn action-btn--primary"
                    @click="refresh"
                    :disabled="announcementsLoading || messagesLoading"
                >
                    {{ (announcementsLoading || messagesLoading) ? "Refreshing…" : "↻ Refresh" }}
                </button>
            </div>

            <!-- ══════════════ ANNOUNCEMENTS ══════════════ -->
            <template v-if="activeTab === 'announcements'">
                <div v-if="announcementsError" class="state-msg state-msg--error">
                    ⚠️ {{ announcementsError.message || announcementsError }}
                </div>
                <div v-else-if="announcementsLoading" class="state-msg">Loading announcements…</div>

                <template v-else>
                    <div v-if="announcements.length === 0" class="empty-state">
                        <div class="empty-icon">📭</div>
                        <p class="empty-title">No announcements yet</p>
                        <p class="empty-sub">Check back later — admins will post updates here.</p>
                    </div>

                    <div v-else class="cards-list">
                        <div
                            v-for="ann in announcements"
                            :key="ann.id"
                            class="request-card"
                            :class="{ 'request-card--expanded': expandedAnnouncementId === ann.id }"
                        >
                            <!-- Card header -->
                            <div class="card-header" @click="toggleAnnouncement(ann.id)">
                                <div class="card-header-left">
                                    <span class="ann-icon">📢</span>
                                    <span class="card-company">{{ ann.title || "Announcement" }}</span>
                                    <span
                                        v-if="ann.priority"
                                        class="status-pill"
                                        :style="{
                                            background: getPriorityColor(ann.priority) + '22',
                                            color: getPriorityColor(ann.priority),
                                            borderColor: getPriorityColor(ann.priority),
                                        }"
                                    >{{ ann.priority }}</span>
                                </div>
                                <div class="card-header-right">
                                    <span class="card-meta">{{ formatDate(ann.created_at) }}</span>
                                    <span class="expand-caret">{{ expandedAnnouncementId === ann.id ? '▲' : '▼' }}</span>
                                </div>
                            </div>

                            <!-- Expanded body -->
                            <Transition name="slide">
                                <div v-if="expandedAnnouncementId === ann.id" class="card-body">
                                    <div class="msg-meta-row">
                                        <span class="info-label">From</span>
                                        <span class="info-value">{{ ann.author || "Admin" }}</span>
                                        <span class="msg-time">{{ formatTime(ann.created_at) }}</span>
                                    </div>
                                    <p class="msg-body-text">{{ ann.body || ann.message || ann.content || "No content." }}</p>
                                    <div v-if="ann.tags && ann.tags.length" class="chips-row">
                                        <span
                                            v-for="tag in ann.tags"
                                            :key="tag"
                                            class="chip chip--tag"
                                        >{{ tag }}</span>
                                    </div>
                                </div>
                            </Transition>
                        </div>
                    </div>
                </template>
            </template>

            <!-- ══════════════ REQUEST MESSAGES ══════════════ -->
            <template v-else>
                <div v-if="messagesError" class="state-msg state-msg--error">
                    ⚠️ {{ messagesError.message || messagesError }}
                </div>
                <div v-else-if="messagesLoading" class="state-msg">Loading messages…</div>

                <template v-else>
                    <div v-if="groupedMessages.length === 0" class="empty-state">
                        <div class="empty-icon">💬</div>
                        <p class="empty-title">No messages yet</p>
                        <p class="empty-sub">
                            Once your team sends an update about one of your requests,<br/>
                            it will appear here.
                        </p>
                        <RouterLink to="/detail/my-requests">
                            <button class="action-btn action-btn--primary" style="margin-top:1rem;">
                                View My Requests
                            </button>
                        </RouterLink>
                    </div>

                    <div v-else class="cards-list">
                        <div
                            v-for="thread in groupedMessages"
                            :key="thread.contactId"
                            class="request-card"
                            :class="{ 'request-card--expanded': expandedThreadId === thread.contactId }"
                        >
                            <!-- Thread header -->
                            <div class="card-header" @click="toggleThread(thread.contactId)">
                                <div class="card-header-left">
                                    <span class="ann-icon">💬</span>
                                    <span class="card-company">{{ thread.companyName }}</span>
                                    <span class="status-pill msg-count-pill">
                                        {{ thread.messages.length }} msg{{ thread.messages.length !== 1 ? 's' : '' }}
                                    </span>
                                </div>
                                <div class="card-header-right">
                                    <span class="card-meta">{{ toDisplayName(thread.category) }}</span>
                                    <span class="expand-caret">{{ expandedThreadId === thread.contactId ? '▲' : '▼' }}</span>
                                </div>
                            </div>

                            <!-- Thread messages -->
                            <Transition name="slide">
                                <div v-if="expandedThreadId === thread.contactId" class="card-body thread-body">
                                    <div
                                        v-for="msg in thread.messages"
                                        :key="msg.id"
                                        class="message-bubble"
                                    >
                                        <div class="bubble-header">
                                            <span class="bubble-author">{{ msg.sender || msg.author || "Team" }}</span>
                                            <span class="bubble-time">{{ formatDate(msg.created_at) }} · {{ formatTime(msg.created_at) }}</span>
                                        </div>
                                        <p class="bubble-text">{{ msg.body || msg.message || msg.content || "—" }}</p>
                                    </div>
                                </div>
                            </Transition>
                        </div>
                    </div>
                </template>
            </template>

        </div>
    </div>
</template>

<style scoped>
/* ── Page shell (matches user-dashboard) ── */
.page-wrapper {
    min-height: 100vh;
    background: linear-gradient(135deg, #0fefaa 0%, #11ede2 100%);
    position: relative;
    overflow-x: hidden;
    padding: 4rem 2rem;
    display: flex;
    justify-content: center;
}

.bg-circle {
    position: fixed;
    right: -220px;
    top: 50%;
    transform: translateY(-50%);
    width: 700px;
    height: 700px;
    border-radius: 50%;
    background: #ffffff;
    z-index: 0;
    pointer-events: none;
    opacity: 0.45;
}

.panel-content {
    position: relative;
    z-index: 1;
    width: 100%;
    max-width: 820px;
    display: flex;
    flex-direction: column;
    gap: 2rem;
}

/* ── Header ── */
.panel-header { display: flex; flex-direction: column; gap: 0.5rem; }

.back-link {
    font-family: "Red Hat Text", sans-serif;
    font-weight: 600;
    font-size: 0.9rem;
    color: #171642;
    text-decoration: none;
    opacity: 0.6;
    transition: opacity 0.2s;
    width: fit-content;
}
.back-link:hover { opacity: 1; }

.panel-title {
    font-family: "Sora", sans-serif;
    font-weight: 800;
    font-size: 3.375rem;
    color: #171642;
    line-height: 1.1;
    margin: 0;
}

.panel-subtitle {
    font-family: "Red Hat Text", sans-serif;
    font-size: 1rem;
    color: #171642;
    opacity: 0.65;
    margin: 0;
}

/* ── Top actions row ── */
.top-actions {
    display: flex;
    gap: 0.75rem;
    flex-wrap: wrap;
    align-items: center;
}

/* ── Dropdown ── */
.dropdown-wrap {
    position: relative;
    display: inline-flex;
    align-items: center;
}

.tab-dropdown {
    appearance: none;
    -webkit-appearance: none;
    padding: 0.65rem 2.6rem 0.65rem 1.2rem;
    font-family: "Red Hat Text", sans-serif;
    font-weight: 700;
    font-size: 0.9rem;
    border-radius: 2rem;
    border: 2px solid #171642;
    background: #ffffff;
    color: #171642;
    cursor: pointer;
    transition: all 0.25s;
    outline: none;
}
.tab-dropdown:hover { background: #f4fdfb; }
.tab-dropdown:focus { box-shadow: 0 0 0 3px rgba(15,239,170,0.35); }

.dropdown-caret {
    position: absolute;
    right: 1rem;
    font-size: 0.8rem;
    color: #171642;
    pointer-events: none;
    user-select: none;
}

/* ── Action button ── */
.action-btn {
    padding: 0.65rem 1.5rem;
    font-family: "Red Hat Text", sans-serif;
    font-weight: 700;
    font-size: 0.9rem;
    border-radius: 2rem;
    border: 2px solid #171642;
    cursor: pointer;
    transition: all 0.25s;
    text-decoration: none;
    display: inline-flex;
    align-items: center;
    gap: 0.4rem;
    white-space: nowrap;
}
.action-btn--primary { background: #171642; color: #ffffff; border-color: #171642; }
.action-btn--primary:hover { background: #2a2870; border-color: #2a2870; }
.action-btn--primary:disabled { opacity: 0.5; cursor: not-allowed; }

/* ── State messages ── */
.state-msg {
    font-family: "Red Hat Text", sans-serif;
    font-size: 1rem;
    color: #171642;
    opacity: 0.65;
    text-align: center;
    padding: 2rem 0;
}
.state-msg--error { opacity: 1; color: #c0392b; }

/* ── Empty state ── */
.empty-state {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 0.75rem;
    background: rgba(255,255,255,0.6);
    border-radius: 1.5rem;
    padding: 3rem 2rem;
    text-align: center;
    backdrop-filter: blur(8px);
}
.empty-icon { font-size: 3rem; }
.empty-title {
    font-family: "Sora", sans-serif;
    font-weight: 800;
    font-size: 1.3rem;
    color: #171642;
    margin: 0;
}
.empty-sub {
    font-family: "Red Hat Text", sans-serif;
    font-size: 0.95rem;
    color: #676789;
    line-height: 1.6;
    margin: 0;
}

/* ── Cards list ── */
.cards-list { display: flex; flex-direction: column; gap: 0.85rem; }

/* ── Request card ── */
.request-card {
    background: #ffffff;
    border-radius: 1.25rem;
    box-shadow: 0 4px 18px rgba(23,22,66,0.07);
    overflow: hidden;
    border: 1.5px solid transparent;
    transition: border-color 0.25s, box-shadow 0.25s;
}
.request-card:hover { border-color: #171642; box-shadow: 0 8px 28px rgba(23,22,66,0.12); }
.request-card--expanded { border-color: #171642; }

/* ── Card header ── */
.card-header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 1rem;
    padding: 1.1rem 1.4rem;
    cursor: pointer;
    flex-wrap: wrap;
}

.card-header-left { display: flex; align-items: center; gap: 0.6rem; flex-wrap: wrap; }

.ann-icon { font-size: 1.1rem; flex-shrink: 0; }

.card-company {
    font-family: "Sora", sans-serif;
    font-weight: 800;
    font-size: 1rem;
    color: #171642;
}

.status-pill {
    font-family: "Red Hat Text", sans-serif;
    font-size: 0.72rem;
    font-weight: 700;
    border-radius: 2rem;
    padding: 0.2rem 0.65rem;
    border: 1.5px solid;
    white-space: nowrap;
}

.msg-count-pill {
    background: rgba(17,237,226,0.12);
    color: #0e9d98;
    border-color: #11ede2;
}

.card-header-right { display: flex; align-items: center; gap: 0.6rem; flex-shrink: 0; }

.card-meta {
    font-family: "Red Hat Text", sans-serif;
    font-size: 0.82rem;
    color: #676789;
}

.expand-caret { font-size: 0.7rem; color: #171642; opacity: 0.4; user-select: none; }

/* ── Card body ── */
.card-body {
    padding: 1.25rem 1.4rem 1.4rem;
    display: flex;
    flex-direction: column;
    gap: 1rem;
    border-top: 1.5px solid #f0f0f8;
}

/* ── Announcement body ── */
.msg-meta-row {
    display: flex;
    align-items: baseline;
    gap: 0.5rem;
    flex-wrap: wrap;
}

.info-label {
    font-family: "Red Hat Text", sans-serif;
    font-size: 0.72rem;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.07em;
    color: #171642;
    opacity: 0.45;
}

.info-value {
    font-family: "Red Hat Text", sans-serif;
    font-size: 0.95rem;
    font-weight: 600;
    color: #171642;
}

.msg-time {
    font-family: "Red Hat Text", sans-serif;
    font-size: 0.8rem;
    color: #676789;
    margin-left: auto;
}

.msg-body-text {
    font-family: "Red Hat Text", sans-serif;
    font-size: 0.9rem;
    color: #676789;
    line-height: 1.65;
    margin: 0;
    background: #f8f8fd;
    border-radius: 0.65rem;
    padding: 0.85rem 1rem;
}

/* ── Chips ── */
.chips-row { display: flex; flex-wrap: wrap; gap: 0.45rem; }

.chip {
    font-family: "Red Hat Text", sans-serif;
    font-size: 0.8rem;
    font-weight: 500;
    border: 1.5px solid #cacadd;
    border-radius: 2rem;
    padding: 0.25rem 0.75rem;
    color: #171642;
    white-space: nowrap;
}
.chip--tag { background: #e8fdf5; border-color: #0fefaa; color: #0a8f65; }

/* ── Thread messages ── */
.thread-body { gap: 0.65rem; }

.message-bubble {
    background: #f4fdfb;
    border-left: 3px solid #0fefaa;
    border-radius: 0 0.65rem 0.65rem 0;
    padding: 0.75rem 1rem;
    display: flex;
    flex-direction: column;
    gap: 0.35rem;
}

.bubble-header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 0.5rem;
    flex-wrap: wrap;
}

.bubble-author {
    font-family: "Red Hat Text", sans-serif;
    font-size: 0.78rem;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.06em;
    color: #0a8f65;
}

.bubble-time {
    font-family: "Red Hat Text", sans-serif;
    font-size: 0.75rem;
    color: #676789;
}

.bubble-text {
    font-family: "Red Hat Text", sans-serif;
    font-size: 0.9rem;
    color: #171642;
    line-height: 1.6;
    margin: 0;
}

/* ── Slide transition ── */
.slide-enter-active { transition: all 0.22s ease; }
.slide-leave-active { transition: all 0.18s ease; }
.slide-enter-from, .slide-leave-to { opacity: 0; transform: translateY(-8px); }

/* ── Responsive ── */
@media (max-width: 600px) {
    .panel-title { font-size: 2.2rem; }
    .top-actions { flex-direction: column; align-items: stretch; }
    .tab-dropdown { width: 100%; }
}
</style>