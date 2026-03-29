<script setup>
import { ref, onMounted } from "vue";
import { createClient } from "@supabase/supabase-js";
import { useRouter } from "vue-router";

const supabaseUrl = "https://uvzsspviybmxcwyffpkh.supabase.co";
const supabaseAnonKey =
    "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZ" +
    "SIsInJlZiI6InV2enNzcHZpeWJteGN3eWZmcGtoIiwicm9sZSI6ImFub24iLCJpYXQiOjE3NzQ2NDc2OTQsImV4cCI6MjA5MDIyMzY5NH0.fdXoza3nOW7NXNSFJi0aVgf1ZX6hMoKfQ0oiysftUdc";
const supabase = createClient(supabaseUrl, supabaseAnonKey);

const router = useRouter();

// --- Session guard ---
function getSession() {
    try { return JSON.parse(localStorage.getItem("radianti_session") || "null"); }
    catch { return null; }
}

// --- Existing announcements ---
const announcements   = ref([]);
const listLoading     = ref(false);
const listError       = ref(null);
const confirmDeleteId = ref(null);

async function fetchAnnouncements() {
    listLoading.value = true;
    listError.value   = null;
    const { data, error } = await supabase
        .from("announcements")
        .select("*")
        .order("created_at", { ascending: false });
    if (error) { listError.value = error; announcements.value = []; }
    else        { announcements.value = data || []; }
    listLoading.value = false;
}

async function deleteAnnouncement(id) {
    const { error } = await supabase.from("announcements").delete().eq("id", id);
    if (!error) {
        announcements.value = announcements.value.filter(a => a.id !== id);
        confirmDeleteId.value = null;
    }
}

// --- Compose form ---
const form = ref({
    title:    "",
    body:     "",
    priority: "info",
    author:   "",
    tags:     "",   // comma-separated input → stored as array
});
const sending     = ref(false);
const sendError   = ref(null);
const sendSuccess = ref(false);

const priorityOptions = [
    { value: "info",   label: "ℹ️  Info"   },
    { value: "low",    label: "🟢 Low"     },
    { value: "medium", label: "🟡 Medium"  },
    { value: "high",   label: "🔴 High"    },
];

function resetForm() {
    form.value = { title: "", body: "", priority: "info", author: "", tags: "" };
}

async function sendAnnouncement() {
    if (!form.value.title.trim() || !form.value.body.trim()) return;

    sending.value     = true;
    sendError.value   = null;
    sendSuccess.value = false;

    const tagsArray = form.value.tags
        .split(",")
        .map(t => t.trim())
        .filter(Boolean);

    const payload = {
        title:    form.value.title.trim(),
        body:     form.value.body.trim(),
        priority: form.value.priority,
        author:   form.value.author.trim() || "Admin",
        tags:     tagsArray,
    };

    const { error } = await supabase.from("announcements").insert([payload]);

    if (error) {
        sendError.value = error;
    } else {
        sendSuccess.value = true;
        resetForm();
        await fetchAnnouncements();
        setTimeout(() => { sendSuccess.value = false; }, 3500);
    }
    sending.value = false;
}

// --- Helpers ---
function formatDate(val) {
    if (!val) return "";
    const d = new Date(val);
    return Number.isNaN(d.getTime())
        ? val
        : d.toLocaleDateString("en-GB", { day: "numeric", month: "short", year: "numeric" });
}

const priorityColors = {
    high:   "#ef4444",
    medium: "#f59e0b",
    low:    "#0fefaa",
    info:   "#11ede2",
};
function getPriorityColor(p) {
    return priorityColors[(p || "info").toLowerCase()] ?? "#11ede2";
}

onMounted(() => {
    const s = getSession();
    if (!s || s.role !== "moderator") {
        router.push("/");
        return;
    }
    fetchAnnouncements();
});
</script>

<template>
    <div class="page-wrapper">
        <div class="bg-circle"></div>

        <div class="panel-content">

            <!-- Header -->
            <div class="panel-header">
                <RouterLink to="/detail/back" class="back-link">← Admin Dashboard</RouterLink>
                <h1 class="panel-title">Announcements</h1>
                <p class="panel-subtitle">Post updates visible to all users</p>
            </div>

            <!-- ══════════ COMPOSE FORM ══════════ -->
            <div class="compose-card">
                <h2 class="section-title">New Announcement</h2>

                <!-- Title -->
                <div class="form-group">
                    <label class="form-label">Title <span class="required">*</span></label>
                    <input
                        v-model="form.title"
                        class="form-input"
                        type="text"
                        placeholder="e.g. Platform update — May 2025"
                    />
                </div>

                <!-- Body -->
                <div class="form-group">
                    <label class="form-label">Message <span class="required">*</span></label>
                    <textarea
                        v-model="form.body"
                        class="form-input form-textarea"
                        rows="5"
                        placeholder="Write your announcement here…"
                    ></textarea>
                </div>

                <!-- Priority + Author row -->
                <div class="form-row">
                    <div class="form-group form-group--half">
                        <label class="form-label">Priority</label>
                        <div class="priority-group">
                            <button
                                v-for="opt in priorityOptions"
                                :key="opt.value"
                                class="priority-btn"
                                :class="{ 'priority-btn--active': form.priority === opt.value }"
                                :style="form.priority === opt.value
                                    ? { background: getPriorityColor(opt.value) + '22', borderColor: getPriorityColor(opt.value), color: getPriorityColor(opt.value) }
                                    : {}"
                                @click="form.priority = opt.value"
                                type="button"
                            >{{ opt.label }}</button>
                        </div>
                    </div>

                    <div class="form-group form-group--half">
                        <label class="form-label">Author name</label>
                        <input
                            v-model="form.author"
                            class="form-input"
                            type="text"
                            placeholder="Admin"
                        />
                    </div>
                </div>

                <!-- Tags -->
                <div class="form-group">
                    <label class="form-label">Tags <span class="form-hint">(comma-separated)</span></label>
                    <input
                        v-model="form.tags"
                        class="form-input"
                        type="text"
                        placeholder="e.g. Platform, Update, Maintenance"
                    />
                </div>

                <!-- Feedback -->
                <Transition name="fade">
                    <div v-if="sendSuccess" class="feedback feedback--success">
                        ✅ Announcement sent successfully!
                    </div>
                </Transition>
                <Transition name="fade">
                    <div v-if="sendError" class="feedback feedback--error">
                        ⚠️ {{ sendError.message || sendError }}
                    </div>
                </Transition>

                <!-- Submit -->
                <div class="form-actions">
                    <button
                        class="action-btn action-btn--ghost"
                        @click="resetForm"
                        type="button"
                        :disabled="sending"
                    >Clear</button>
                    <button
                        class="action-btn action-btn--primary"
                        @click="sendAnnouncement"
                        type="button"
                        :disabled="sending || !form.title.trim() || !form.body.trim()"
                    >
                        {{ sending ? "Sending…" : "📢 Send Announcement" }}
                    </button>
                </div>
            </div>

            <!-- ══════════ EXISTING ANNOUNCEMENTS ══════════ -->
            <div class="section-header-row">
                <h2 class="section-title">Sent Announcements</h2>
                <button class="action-btn action-btn--ghost" @click="fetchAnnouncements" :disabled="listLoading">
                    {{ listLoading ? "Refreshing…" : "↻ Refresh" }}
                </button>
            </div>

            <div v-if="listError" class="state-msg state-msg--error">
                ⚠️ {{ listError.message || listError }}
            </div>
            <div v-else-if="listLoading" class="state-msg">Loading announcements…</div>

            <template v-else>
                <div v-if="announcements.length === 0" class="empty-state">
                    <div class="empty-icon">📭</div>
                    <p class="empty-title">No announcements yet</p>
                    <p class="empty-sub">Use the form above to send your first one.</p>
                </div>

                <div v-else class="cards-list">
                    <div
                        v-for="ann in announcements"
                        :key="ann.id"
                        class="ann-card"
                    >
                        <div class="ann-card-top">
                            <div class="ann-card-left">
                                <span
                                    class="priority-pill"
                                    :style="{
                                        background: getPriorityColor(ann.priority) + '22',
                                        color: getPriorityColor(ann.priority),
                                        borderColor: getPriorityColor(ann.priority),
                                    }"
                                >{{ ann.priority || 'info' }}</span>
                                <span class="ann-title">{{ ann.title }}</span>
                            </div>
                            <div class="ann-card-right">
                                <span class="ann-meta">{{ ann.author || 'Admin' }} · {{ formatDate(ann.created_at) }}</span>
                                <!-- Delete -->
                                <button
                                    v-if="confirmDeleteId !== ann.id"
                                    class="delete-btn"
                                    @click="confirmDeleteId = ann.id"
                                    title="Delete"
                                >🗑</button>
                                <div v-else class="confirm-delete">
                                    <span class="confirm-label">Delete?</span>
                                    <button class="action-btn action-btn--danger-sm" @click="deleteAnnouncement(ann.id)">Yes</button>
                                    <button class="action-btn action-btn--ghost-sm" @click="confirmDeleteId = null">No</button>
                                </div>
                            </div>
                        </div>
                        <p class="ann-body">{{ ann.body }}</p>
                        <div v-if="ann.tags && ann.tags.length" class="chips-row">
                            <span v-for="tag in ann.tags" :key="tag" class="chip chip--tag">{{ tag }}</span>
                        </div>
                    </div>
                </div>
            </template>

        </div>
    </div>
</template>

<style scoped>
/* ── Page shell ── */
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

/* ── Compose card ── */
.compose-card {
    background: #ffffff;
    border-radius: 1.5rem;
    box-shadow: 0 4px 20px rgba(23,22,66,0.07);
    padding: 2rem 2rem 1.5rem;
    display: flex;
    flex-direction: column;
    gap: 1.25rem;
}

.section-title {
    font-family: "Sora", sans-serif;
    font-weight: 800;
    font-size: 1.3rem;
    color: #171642;
    margin: 0;
}

.section-header-row {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 1rem;
}

/* ── Form ── */
.form-group {
    display: flex;
    flex-direction: column;
    gap: 0.4rem;
}

.form-group--half { flex: 1; }

.form-row {
    display: flex;
    gap: 1.25rem;
    flex-wrap: wrap;
}

.form-label {
    font-family: "Red Hat Text", sans-serif;
    font-size: 0.78rem;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.07em;
    color: #171642;
    opacity: 0.55;
}

.required { color: #ef4444; opacity: 1; }

.form-hint {
    font-weight: 400;
    text-transform: none;
    letter-spacing: 0;
    opacity: 0.7;
    font-size: 0.75rem;
}

.form-input {
    font-family: "Red Hat Text", sans-serif;
    font-size: 0.95rem;
    color: #171642;
    background: #f8f8fd;
    border: 1.5px solid #e0e0f0;
    border-radius: 0.75rem;
    padding: 0.65rem 0.9rem;
    outline: none;
    transition: border-color 0.2s, box-shadow 0.2s;
    width: 100%;
    box-sizing: border-box;
}
.form-input:focus {
    border-color: #0fefaa;
    box-shadow: 0 0 0 3px rgba(15,239,170,0.2);
}

.form-textarea {
    resize: vertical;
    min-height: 120px;
    line-height: 1.6;
}

/* ── Priority buttons ── */
.priority-group {
    display: flex;
    gap: 0.5rem;
    flex-wrap: wrap;
}

.priority-btn {
    font-family: "Red Hat Text", sans-serif;
    font-size: 0.8rem;
    font-weight: 700;
    border: 1.5px solid #cacadd;
    border-radius: 2rem;
    padding: 0.3rem 0.85rem;
    background: transparent;
    color: #171642;
    cursor: pointer;
    transition: all 0.2s;
}
.priority-btn:hover { border-color: #171642; }
.priority-btn--active { font-weight: 800; }

/* ── Feedback banners ── */
.feedback {
    font-family: "Red Hat Text", sans-serif;
    font-size: 0.9rem;
    font-weight: 600;
    padding: 0.75rem 1rem;
    border-radius: 0.75rem;
}
.feedback--success { background: #e8fdf5; color: #0a8f65; }
.feedback--error   { background: #fef2f2; color: #c0392b; }

/* ── Form actions ── */
.form-actions {
    display: flex;
    gap: 0.75rem;
    justify-content: flex-end;
    flex-wrap: wrap;
}

/* ── Action buttons ── */
.action-btn {
    padding: 0.65rem 1.5rem;
    font-family: "Red Hat Text", sans-serif;
    font-weight: 700;
    font-size: 0.9rem;
    border-radius: 2rem;
    border: 2px solid #171642;
    cursor: pointer;
    transition: all 0.25s;
    display: inline-flex;
    align-items: center;
    gap: 0.4rem;
    white-space: nowrap;
    background: transparent;
    color: #171642;
}
.action-btn--primary { background: #171642; color: #fff; border-color: #171642; }
.action-btn--primary:hover:not(:disabled) { background: #2a2870; border-color: #2a2870; }
.action-btn--primary:disabled { opacity: 0.45; cursor: not-allowed; }
.action-btn--ghost { border-color: #cacadd; color: #676789; }
.action-btn--ghost:hover:not(:disabled) { border-color: #171642; color: #171642; }
.action-btn--ghost:disabled { opacity: 0.45; cursor: not-allowed; }

.action-btn--danger-sm {
    padding: 0.25rem 0.75rem;
    font-size: 0.78rem;
    border-radius: 2rem;
    border: 1.5px solid #ef4444;
    background: #fef2f2;
    color: #ef4444;
    font-family: "Red Hat Text", sans-serif;
    font-weight: 700;
    cursor: pointer;
    transition: all 0.2s;
}
.action-btn--danger-sm:hover { background: #ef4444; color: #fff; }

.action-btn--ghost-sm {
    padding: 0.25rem 0.75rem;
    font-size: 0.78rem;
    border-radius: 2rem;
    border: 1.5px solid #cacadd;
    background: transparent;
    color: #676789;
    font-family: "Red Hat Text", sans-serif;
    font-weight: 700;
    cursor: pointer;
    transition: all 0.2s;
}
.action-btn--ghost-sm:hover { border-color: #171642; color: #171642; }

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

/* ── Announcement cards ── */
.cards-list { display: flex; flex-direction: column; gap: 0.85rem; }

.ann-card {
    background: #ffffff;
    border-radius: 1.25rem;
    box-shadow: 0 4px 18px rgba(23,22,66,0.07);
    padding: 1.25rem 1.4rem;
    display: flex;
    flex-direction: column;
    gap: 0.75rem;
    border: 1.5px solid transparent;
    transition: border-color 0.25s, box-shadow 0.25s;
}
.ann-card:hover { border-color: #e0e0f0; box-shadow: 0 8px 28px rgba(23,22,66,0.1); }

.ann-card-top {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 1rem;
    flex-wrap: wrap;
}

.ann-card-left { display: flex; align-items: center; gap: 0.6rem; flex-wrap: wrap; }

.priority-pill {
    font-family: "Red Hat Text", sans-serif;
    font-size: 0.7rem;
    font-weight: 700;
    border-radius: 2rem;
    padding: 0.2rem 0.6rem;
    border: 1.5px solid;
    white-space: nowrap;
    text-transform: capitalize;
}

.ann-title {
    font-family: "Sora", sans-serif;
    font-weight: 800;
    font-size: 1rem;
    color: #171642;
}

.ann-card-right {
    display: flex;
    align-items: center;
    gap: 0.75rem;
    flex-shrink: 0;
}

.ann-meta {
    font-family: "Red Hat Text", sans-serif;
    font-size: 0.8rem;
    color: #676789;
}

.delete-btn {
    background: none;
    border: none;
    cursor: pointer;
    font-size: 1rem;
    opacity: 0.35;
    transition: opacity 0.2s;
    padding: 0;
    line-height: 1;
}
.delete-btn:hover { opacity: 1; }

.confirm-delete {
    display: flex;
    align-items: center;
    gap: 0.4rem;
}
.confirm-label {
    font-family: "Red Hat Text", sans-serif;
    font-size: 0.8rem;
    font-weight: 600;
    color: #ef4444;
}

.ann-body {
    font-family: "Red Hat Text", sans-serif;
    font-size: 0.9rem;
    color: #676789;
    line-height: 1.65;
    margin: 0;
    background: #f8f8fd;
    border-radius: 0.65rem;
    padding: 0.75rem 1rem;
}

/* ── Chips ── */
.chips-row { display: flex; flex-wrap: wrap; gap: 0.4rem; }
.chip {
    font-family: "Red Hat Text", sans-serif;
    font-size: 0.78rem;
    font-weight: 500;
    border: 1.5px solid #cacadd;
    border-radius: 2rem;
    padding: 0.2rem 0.65rem;
    color: #171642;
    white-space: nowrap;
}
.chip--tag { background: #e8fdf5; border-color: #0fefaa; color: #0a8f65; }

/* ── Fade transition ── */
.fade-enter-active, .fade-leave-active { transition: opacity 0.3s; }
.fade-enter-from, .fade-leave-to { opacity: 0; }

/* ── Responsive ── */
@media (max-width: 600px) {
    .panel-title { font-size: 2.2rem; }
    .form-row { flex-direction: column; }
    .form-actions { justify-content: stretch; }
    .action-btn { width: 100%; justify-content: center; }
}
</style>