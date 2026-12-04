<script setup>
import { ref, reactive, computed, onMounted, onUnmounted, watch } from "vue";
import { invoke } from "@tauri-apps/api/core";
import { listen } from "@tauri-apps/api/event";
import { getCurrentWindow } from "@tauri-apps/api/window";
import {
  enable as enableAutostart,
  disable as disableAutostart,
  isEnabled,
} from "@tauri-apps/plugin-autostart";

// ---------- 语言 ----------
const lang = ref(localStorage.getItem("lang") || "zh");
const I18N = {
  zh: {
    appName: "分辨率快速切换",
    autostart: "开机自启",
    dark: "深色模式",
    langBtn: "中文 / EN",
    plans: "我的方案",
    newPlan: "新建方案",
    noPlans: "还没有方案，点击右上角新建",
    monitor: "显示器",
    renameMonitor: "重命名",
    monitorNameTitle: "自定义显示器名称",
    monitorNamePlaceholder: "输入显示器名称，留空则恢复默认",
    monitorNameHint: "仅用于 SnapRes 界面展示，不会修改显示器硬件名称。",
    monitorsInPlan: "方案中的显示器",
    addMonitor: "添加显示器",
    removeMonitor: "移除此显示器",
    noPlanDisplays: "至少添加一台显示器",
    resolution: "分辨率",
    refresh: "刷新率",
    hdr: "HDR",
    bits: "色深",
    current: "当前",
    edit: "方案详情",
    planName: "方案名称",
    save: "保存",
    apply: "应用",
    saved: "已保存",
    applied: "已应用",
    appliedTo: "已成功应用至 {names}",
    partialApply: "；以下显示器应用失败：{names}",
    delete: "删除",
    moveUp: "上移",
    moveDown: "下移",
    editPlan: "编辑",
    detailEmpty: "点击左侧方案进行查看与编辑",
    hdrOn: "开",
    hdrOff: "关",
    hdrUnsupported: "不支持",
    newPlanTitle: "新建方案",
    cancel: "取消",
    confirm: "确定",
    namePlaceholder: "输入方案名称",
    unsaved: "有未保存的修改",
    confirmDelete: "确定删除该方案？",
    deleteTitle: "删除方案",
    deleteHint: "删除后不可恢复，该方案绑定的快捷键会一并移除。",
    bitsUnit: "bit",
    hzUnit: "Hz",
    connectedMonitors: "已连接 {count} 台显示器",
    displayNumber: "显示器 {index}",
    noMonitors: "未检测到已连接的显示器",
    disconnectedMonitor: "已断开",
    needName: "请输入方案名称",
    notFound: "所选显示器已断开",
    shortcut: "快捷键",
    bind: "点击绑定",
    unbind: "清除",
    pressKey: "请按下组合键",
    needMod: "需包含 Ctrl / Alt / Shift / Win 之一",
    taken: "该快捷键已被占用",
    bindFail: "快捷键注册失败，可能被其他程序占用",
    cycleShortcut: "循环切换快捷键",
    trayTip: "右键托盘图标可直接应用方案",
    settings: "设置",
    appearance: "外观",
    startup: "启动",
    shortcutSection: "快捷键",
    windowSection: "窗口行为",
    darkDesc: "在浅色与深色主题之间切换",
    autostartDesc: "登录 Windows 后自动启动程序",
    autostartOn: "已开启开机自启",
    autostartOff: "已关闭开机自启",
    autostartBusy: "正在设置…",
    autostartOnInfo: "已开启 · 登录系统后将自动启动",
    autostartOffInfo: "已关闭 · 不会随系统启动",
    autostartFail: "开机自启设置失败",
    cycleDesc: "按顺序循环切换到下一个方案",
    shortcutDesc: "点击后按下组合键即可录制，需包含 Ctrl / Alt / Shift / Win",
    escHint: "Esc 取消",
    closePrompt: "关闭窗口时询问",
    closePromptDesc: "关闭时先询问是退出程序还是隐藏到托盘",
    closeActionWhenOff: "不询问时执行",
    closeTray: "隐藏到托盘",
    closeExit: "直接退出",
    closeTitle: "关闭程序？",
    closeText: "你想直接关闭程序，还是隐藏到托盘在后台继续运行？",
    remember: "记住我的选择，不再询问",
    rememberHint: "之后可在设置中重新开启询问",
    quitApp: "直接关闭",
    hideToTray: "隐藏到托盘",
    hiddenToTray: "已隐藏到托盘，可从托盘图标重新打开",
    back: "返回",
  },
  en: {
    appName: "Resolution Switcher",
    autostart: "Autostart",
    dark: "Dark Mode",
    langBtn: "EN / 中文",
    plans: "My Plans",
    newPlan: "New Plan",
    noPlans: "No plans yet. Click New Plan.",
    monitor: "Monitor",
    renameMonitor: "Rename",
    monitorNameTitle: "Custom display name",
    monitorNamePlaceholder: "Enter a display name; leave blank to reset",
    monitorNameHint: "Shown only in SnapRes; the monitor's hardware name is unchanged.",
    monitorsInPlan: "Displays in this plan",
    addMonitor: "Add display",
    removeMonitor: "Remove display",
    noPlanDisplays: "Add at least one display",
    resolution: "Resolution",
    refresh: "Refresh",
    hdr: "HDR",
    bits: "Color depth",
    current: "Current",
    edit: "Plan Details",
    planName: "Plan name",
    save: "Save",
    apply: "Apply",
    saved: "Saved",
    applied: "Applied",
    appliedTo: "Successfully applied to {names}",
    partialApply: "; these displays could not be applied: {names}",
    delete: "Delete",
    moveUp: "Move up",
    moveDown: "Move down",
    editPlan: "Edit",
    detailEmpty: "Select a plan on the left to view & edit",
    hdrOn: "On",
    hdrOff: "Off",
    hdrUnsupported: "N/A",
    newPlanTitle: "New Plan",
    cancel: "Cancel",
    confirm: "OK",
    namePlaceholder: "Enter plan name",
    unsaved: "Unsaved changes",
    confirmDelete: "Delete this plan?",
    deleteTitle: "Delete plan",
    deleteHint:
      "This cannot be undone. Any shortcut bound to this plan will be removed.",
    bitsUnit: "bit",
    hzUnit: "Hz",
    connectedMonitors: "{count} monitor(s) connected",
    displayNumber: "Display {index}",
    noMonitors: "No connected displays detected",
    disconnectedMonitor: "Disconnected",
    needName: "Plan name is required",
    notFound: "Selected monitor is disconnected",
    shortcut: "Shortcut",
    bind: "Click to bind",
    unbind: "Clear",
    pressKey: "Press a key combo",
    needMod: "Must include Ctrl / Alt / Shift / Win",
    taken: "Shortcut already in use",
    bindFail: "Failed to register shortcut, maybe taken by another app",
    cycleShortcut: "Cycle shortcut",
    trayTip: "Right-click the tray icon to apply a plan",
    settings: "Settings",
    appearance: "Appearance",
    startup: "Startup",
    shortcutSection: "Shortcuts",
    windowSection: "Window",
    darkDesc: "Switch between light and dark themes",
    autostartDesc: "Start the app after signing in to Windows",
    autostartOn: "Autostart enabled",
    autostartOff: "Autostart disabled",
    autostartBusy: "Applying…",
    autostartOnInfo: "On · launches automatically after sign-in",
    autostartOffInfo: "Off · will not launch with Windows",
    autostartFail: "Failed to change autostart",
    cycleDesc: "Cycle to the next plan in order",
    shortcutDesc:
      "Click, then press a combo; must include Ctrl / Alt / Shift / Win",
    escHint: "Esc to cancel",
    closePrompt: "Ask when closing",
    closePromptDesc: "Ask whether to quit or hide to the tray when closing",
    closeActionWhenOff: "When not asking",
    closeTray: "Hide to tray",
    closeExit: "Quit",
    closeTitle: "Close the app?",
    closeText:
      "Quit the app, or hide it to the tray and keep running in the background?",
    remember: "Remember my choice, don't ask again",
    rememberHint: "You can re-enable this prompt in Settings",
    quitApp: "Quit",
    hideToTray: "Hide to tray",
    hiddenToTray: "Hidden to tray · reopen from the tray icon",
    back: "Back",
  },
};
const t = computed(() => I18N[lang.value]);
function toggleLang() {
  lang.value = lang.value === "zh" ? "en" : "zh";
  localStorage.setItem("lang", lang.value);
}

// ---------- 深色模式 ----------
// 未手动设置过时跟随系统主题；用户在设置里切换后记为偏好
const prefersDark = window.matchMedia("(prefers-color-scheme: dark)");
const dark = ref(
  localStorage.getItem("dark") === null
    ? prefersDark.matches
    : localStorage.getItem("dark") !== "0",
);
function applyTheme() {
  document.documentElement.dataset.theme = dark.value ? "dark" : "light";
}
function setDark(v) {
  dark.value = v;
  localStorage.setItem("dark", v ? "1" : "0");
}
watch(dark, applyTheme);
prefersDark.addEventListener("change", (e) => {
  if (localStorage.getItem("dark") === null) dark.value = e.matches;
});

// ---------- 自启 ----------
const autostart = ref(false);
const autostartBusy = ref(false);
const autostartErrorMsg = ref("");
const autostartStatus = computed(() => {
  if (autostartBusy.value) return t.value.autostartBusy;
  if (autostartErrorMsg.value)
    return `${t.value.autostartFail}: ${autostartErrorMsg.value}`;
  return autostart.value ? t.value.autostartOnInfo : t.value.autostartOffInfo;
});
const autostartStatusKind = computed(() =>
  autostartBusy.value
    ? "pending"
    : autostartErrorMsg.value
      ? "error"
      : autostart.value
        ? "ok"
        : "off",
);
async function toggleAutostart(v) {
  if (autostartBusy.value) return;
  autostartBusy.value = true;
  autostartErrorMsg.value = "";
  try {
    if (v) await enableAutostart();
    else await disableAutostart();
    autostart.value = v;
    toast(v ? t.value.autostartOn : t.value.autostartOff);
  } catch (e) {
    console.error(e);
    autostart.value = await isEnabled().catch(() => false);
    autostartErrorMsg.value = String(e);
    toast(t.value.autostartFail);
  } finally {
    autostartBusy.value = false;
  }
}

// ---------- 显示器 ----------
const monitors = ref([]);
const monitorNames = ref(
  JSON.parse(localStorage.getItem("monitorNamesV1") || "{}"),
);
watch(
  monitorNames,
  (names) => localStorage.setItem("monitorNamesV1", JSON.stringify(names)),
  { deep: true },
);
let monitorRefreshPromise = null;
/**
 * 枚举显示器。开机自启时显示子系统可能还没就绪，允许带重试地等待。
 */
async function refreshMonitors(attempts = 1) {
  if (monitorRefreshPromise) return monitorRefreshPromise;
  monitorRefreshPromise = (async () => {
    for (let i = 0; i < attempts; i++) {
      try {
        const next = await invoke("list_monitors");
        if (JSON.stringify(monitors.value) !== JSON.stringify(next)) {
          monitors.value = next;
        }
      } catch (e) {
        console.error(e);
      }
      if (monitors.value.length) return monitors.value;
      if (i < attempts - 1) await new Promise((r) => setTimeout(r, 700));
    }
    return monitors.value;
  })();
  try {
    return await monitorRefreshPromise;
  } finally {
    monitorRefreshPromise = null;
  }
}
const monitorOf = (sourceName) =>
  monitors.value.find((m) => m.source_name === sourceName);
const monitorIdentity = (monitor) =>
  monitor?.device_path || monitor?.source_name || "";
const monitorById = (id) =>
  id
    ? monitors.value.find((m) => monitorIdentity(m) === id)
    : undefined;
const connectedMonitorSummary = computed(() =>
  t.value.connectedMonitors.replace("{count}", String(monitors.value.length)),
);
function monitorOptionLabel(monitor, index) {
  const foundIndex = monitors.value.indexOf(monitor);
  const number = t.value.displayNumber.replace(
    "{index}",
    String((foundIndex >= 0 ? foundIndex : index) + 1),
  );
  const hardwareName = monitor.friendly_name || monitor.source_name;
  const customName = monitorNames.value[monitorIdentity(monitor)]?.trim();
  const name = customName || hardwareName;
  const source =
    customName
      ? ` · ${hardwareName}`
      : name === monitor.source_name
        ? ""
        : ` (${monitor.source_name})`;
  return `${number} · ${name}${source}`;
}

const showMonitorRenameDialog = ref(false);
const renameMonitorId = ref("");
const renameMonitorValue = ref("");

function openMonitorRename(config) {
  const monitor = resolveMonitor(config);
  if (!monitor) return;
  renameMonitorId.value = monitorIdentity(monitor);
  renameMonitorValue.value =
    monitorNames.value[renameMonitorId.value] || "";
  showMonitorRenameDialog.value = true;
}

function saveMonitorName() {
  const id = renameMonitorId.value;
  const name = renameMonitorValue.value.trim();
  const updated = { ...monitorNames.value };
  if (name) updated[id] = name;
  else delete updated[id];
  monitorNames.value = updated;
  showMonitorRenameDialog.value = false;
}

function resolveMonitor(config) {
  if (!config) return null;
  const byId = monitorById(config.monitorId);
  if (byId) return byId;
  if (!config.monitorId) {
    const sameSource = monitors.value.filter(
      (m) => m.source_name === config.sourceName,
    );
    if (sameSource.length === 1) return sameSource[0];
    if (config.monitorName) {
      const sameName = monitors.value.filter(
        (m) => m.friendly_name === config.monitorName,
      );
      if (sameName.length === 1) return sameName[0];
    }
  }
  return null;
}

function displayConfigForMonitor(monitor) {
  return {
    monitorId: monitorIdentity(monitor),
    monitorName: monitor.friendly_name || "",
    sourceName: monitor.source_name,
    width: monitor.current.width,
    height: monitor.current.height,
    refresh: monitor.current.refresh,
    hdr: monitor.hdr_enabled,
    bits: monitor.current.bits_per_pixel,
  };
}

function normalizePlan(plan) {
  if (!Array.isArray(plan.displays) || plan.displays.length === 0) {
    if (plan.sourceName) {
      plan.displays = [{
        monitorId: plan.monitorId || "",
        monitorName: plan.monitorName || "",
        sourceName: plan.sourceName,
        width: plan.width || 0,
        height: plan.height || 0,
        refresh: plan.refresh || 0,
        hdr: !!plan.hdr,
        bits: plan.bits || 0,
      }];
    } else {
      plan.displays = [];
    }
  }
  for (const display of plan.displays) {
    if (typeof display.monitorId !== "string") display.monitorId = "";
    if (typeof display.monitorName !== "string") display.monitorName = "";
    if (typeof display.sourceName !== "string") display.sourceName = "";
    if (typeof display.hdr !== "boolean") display.hdr = false;
    if (typeof display.bits !== "number") display.bits = 0;
  }
  if (plan.shortcut === undefined) plan.shortcut = "";
}

function availableMonitors(configs) {
  const assigned = new Set(configs.map((config) => config.monitorId).filter(Boolean));
  return monitors.value.filter(
    (monitor) => !assigned.has(monitorIdentity(monitor)),
  );
}

function monitorOptionsForConfig(config, configs) {
  const assignedElsewhere = new Set(
    configs
      .filter((other) => other !== config)
      .map((other) => other.monitorId)
      .filter(Boolean),
  );
  return monitors.value.filter(
    (monitor) =>
      !assignedElsewhere.has(monitorIdentity(monitor)) ||
      monitorIdentity(monitor) === config.monitorId,
  );
}

function addMonitorConfig(configs, monitorId) {
  const monitor = monitorById(monitorId);
  if (!monitor || configs.some((config) => config.monitorId === monitorId)) {
    return;
  }
  configs.push(displayConfigForMonitor(monitor));
}

function addMonitorFromSelect(configs, event) {
  addMonitorConfig(configs, event.target.value);
  event.target.value = "";
}

function removeMonitorConfig(configs, config) {
  const index = configs.indexOf(config);
  if (index >= 0) configs.splice(index, 1);
}

function displayConfigName(config) {
  const monitor = resolveMonitor(config);
  if (monitor) {
    return monitorOptionLabel(monitor, monitors.value.indexOf(monitor));
  }
  const name =
    monitorNames.value[config.monitorId]?.trim() ||
    config.monitorName ||
    config.sourceName;
  return `${name} · ${t.value.disconnectedMonitor}`;
}

function displayCurrentResolution(config) {
  const monitor = resolveMonitor(config);
  return monitor
    ? `${monitor.current.width}x${monitor.current.height}`
    : "";
}

function onConfigMonitorChange(config) {
  const monitor = monitorById(config.monitorId);
  if (!monitor) return;
  Object.assign(config, displayConfigForMonitor(monitor));
}

function onConfigResolutionChange(config) {
  const list = refreshes(config.sourceName, `${config.width}x${config.height}`);
  if (!list.includes(config.refresh)) {
    config.refresh = preferredRefresh(
      config.sourceName,
      `${config.width}x${config.height}`,
    );
  }
  config.bits = bitsOf(
    config.sourceName,
    `${config.width}x${config.height}`,
    config.refresh,
  );
}

function setConfigResolution(config, value) {
  const [width, height] = value.split("x").map(Number);
  config.width = width || 0;
  config.height = height || 0;
  onConfigResolutionChange(config);
}

function onConfigRefreshChange(config) {
  config.bits = bitsOf(
    config.sourceName,
    `${config.width}x${config.height}`,
    config.refresh,
  );
}

/** 把已保存方案中的设备标识更新为当前枚举到的稳定设备路径和 GDI 名。 */
function migratePlanMonitors() {
  let changed = false;
  for (const plan of plans.value) {
    for (const config of plan.displays) {
      const monitor = resolveMonitor(config);
      if (!monitor) continue;
      const next = displayConfigForMonitor(monitor);
      for (const key of ["monitorId", "monitorName", "sourceName"]) {
        if (config[key] !== next[key]) {
          config[key] = next[key];
          changed = true;
        }
      }
    }
  }
  if (changed) persistPlans();
}

// ---------- 分辨率 / 刷新率列表（拆分两个下拉） ----------
// 常用分辨率置顶，其余按像素面积升序
const PREFERRED = [
  [1920, 1080],
  [2560, 1440],
  [3840, 2160],
];
function priRank(r) {
  const i = PREFERRED.findIndex(([w, h]) => w === r.w && h === r.h);
  return i < 0 ? PREFERRED.length : i;
}
function resolutions(sourceName) {
  const mon = monitorOf(sourceName);
  if (!mon) return [];
  const map = new Map();
  for (const m of mon.modes) {
    const k = `${m.width}x${m.height}`;
    if (!map.has(k)) map.set(k, { w: m.width, h: m.height });
  }
  const arr = [...map.values()];
  arr.sort((a, b) => a.w * a.h - b.w * b.h); // 面积升序
  arr.sort((a, b) => priRank(a) - priRank(b)); // 常用置顶（稳定排序保留升序）
  return arr;
}
function refreshes(sourceName, res) {
  const mon = monitorOf(sourceName);
  if (!mon || !res) return [];
  const [w, h] = res.split("x").map(Number);
  const set = new Set();
  for (const m of mon.modes) {
    if (m.width === w && m.height === h && m.refresh > 0) set.add(m.refresh);
  }
  return [...set].sort((a, b) => a - b);
}
function bitsOf(sourceName, res, refresh) {
  const mon = monitorOf(sourceName);
  if (!mon || !res) return 0;
  const [w, h] = res.split("x").map(Number);
  const m =
    mon.modes.find(
      (x) => x.width === w && x.height === h && x.refresh === refresh,
    ) || mon.modes.find((x) => x.width === w && x.height === h);
  return m ? m.bits_per_pixel : 0;
}
function preferredRefresh(sourceName, res) {
  const list = refreshes(sourceName, res);
  if (!list.length) return 0;
  const mon = monitorOf(sourceName);
  if (
    mon &&
    res === `${mon.current.width}x${mon.current.height}` &&
    list.includes(mon.current.refresh)
  ) {
    return mon.current.refresh;
  }
  return list[list.length - 1]; // 该分辨率下最高刷新率
}

// ---------- 方案（localStorage 持久化 + 后端托管快捷键/托盘菜单） ----------
const plans = ref(JSON.parse(localStorage.getItem("plans") || "[]"));
for (const plan of plans.value) normalizePlan(plan);
function persistPlans() {
  localStorage.setItem("plans", JSON.stringify(plans.value));
}
const cycleShortcut = ref(
  localStorage.getItem("cycleShortcut") || "Ctrl+Alt+R",
);
watch(cycleShortcut, (v) => localStorage.setItem("cycleShortcut", v || ""));

function planPayload(p) {
  const displays = p.displays.map((config) => {
    const monitor = resolveMonitor(config);
    return {
      monitor_id: monitor ? monitorIdentity(monitor) : config.monitorId || null,
      monitor_name: monitor
        ? monitorNames.value[monitorIdentity(monitor)]?.trim() ||
          monitor.friendly_name ||
          ""
        : monitorNames.value[config.monitorId]?.trim() ||
          config.monitorName ||
          "",
      source_name: monitor ? monitor.source_name : config.sourceName,
      width: config.width,
      height: config.height,
      refresh: config.refresh || 0,
      hdr: !!config.hdr,
    };
  });
  const first = displays[0];
  return {
    id: p.id,
    name: p.name,
    source_name: first?.source_name || p.sourceName || "",
    monitor_id: first?.monitor_id || p.monitorId || null,
    width: first?.width || p.width || 0,
    height: first?.height || p.height || 0,
    refresh: first?.refresh || p.refresh || 0,
    hdr: first?.hdr ?? !!p.hdr,
    bits: p.bits || 0,
    shortcut: p.shortcut || null,
    displays,
  };
}
let syncTimer = null;
function scheduleSync() {
  clearTimeout(syncTimer);
  syncTimer = setTimeout(async () => {
    try {
      await invoke("sync_plans", {
        plans: plans.value.map(planPayload),
        cycleShortcut: cycleShortcut.value || "",
      });
    } catch (e) {
      console.error("sync_plans 失败", e);
    }
  }, 250);
}
watch(plans, scheduleSync, { deep: true });
watch(cycleShortcut, scheduleSync);

// ---------- 设置面板 ----------
const showSettings = ref(false);
function toggleSettings() {
  showSettings.value = !showSettings.value;
}
function selectPlan(p) {
  showSettings.value = false;
  selectedId.value = p.id;
}
// ---------- 方案拖拽排序（自定义 pointer 拖拽，支持“跟随鼠标”） ----------
const draggedPlanId = ref(null);
const dragPointer = reactive({ x: 0, y: 0 });
const dragOverIndex = ref(-1);
let dragPending = false;
let dragActive = false;
let dragStartX = 0;
let dragStartY = 0;

const draggedPlan = computed(
  () => plans.value.find((p) => p.id === draggedPlanId.value) || null,
);

function movePlan(planId, offset) {
  const index = plans.value.findIndex((plan) => plan.id === planId);
  const targetIndex = index + offset;
  if (index < 0 || targetIndex < 0 || targetIndex >= plans.value.length) return;
  const [plan] = plans.value.splice(index, 1);
  plans.value.splice(targetIndex, 0, plan);
  persistPlans();
}

function onCardPointerDown(event, plan) {
  if (event.button !== 0) return;
  // 按下在按钮/输入等可交互元素上时不启动拖拽
  if (event.target.closest("button, a, input, select, label")) return;
  dragPending = true;
  dragActive = false;
  dragStartX = event.clientX;
  dragStartY = event.clientY;
  draggedPlanId.value = plan.id;
  try {
    event.currentTarget.setPointerCapture(event.pointerId);
  } catch (e) {
    /* 忽略：部分环境不支持捕获 */
  }
  window.addEventListener("pointermove", onDragPointerMove);
  window.addEventListener("pointerup", onDragPointerUp);
}

function cardAtPoint(x, y) {
  const cards = Array.from(document.querySelectorAll(".plan-card"));
  for (let i = 0; i < cards.length; i++) {
    const r = cards[i].getBoundingClientRect();
    if (x >= r.left && x <= r.right && y >= r.top && y <= r.bottom) {
      return { index: i, rect: r };
    }
  }
  return null;
}

function onDragPointerMove(event) {
  const dx = event.clientX - dragStartX;
  const dy = event.clientY - dragStartY;
  // 移动超过阈值才算拖拽，避免误触
  if (!dragActive && Math.hypot(dx, dy) < 6) return;
  dragActive = true;
  dragPointer.x = event.clientX;
  dragPointer.y = event.clientY;
  const hit = cardAtPoint(event.clientX, event.clientY);
  dragOverIndex.value = hit ? hit.index : -1;
}

function onDragPointerUp() {
  window.removeEventListener("pointermove", onDragPointerMove);
  window.removeEventListener("pointerup", onDragPointerUp);
  const wasActive = dragActive;
  const planId = draggedPlanId.value;
  const sourceIndex = plans.value.findIndex((p) => p.id === planId);
  const overIndex = dragOverIndex.value;

  if (wasActive && sourceIndex >= 0 && overIndex >= 0) {
    // 按悬停卡片的中线决定插入到其前/后
    const hit = cardAtPoint(dragPointer.x, dragPointer.y);
    let insertAt = overIndex;
    if (hit && dragPointer.y > hit.rect.top + hit.rect.height / 2) {
      insertAt = overIndex + 1;
    }
    if (insertAt !== sourceIndex) {
      const [plan] = plans.value.splice(sourceIndex, 1);
      if (insertAt > sourceIndex) insertAt -= 1;
      plans.value.splice(insertAt, 0, plan);
      persistPlans();
    }
  } else if (!wasActive && planId) {
    // 未拖动，视为点击选中
    const p = plans.value.find((item) => item.id === planId);
    if (p) selectPlan(p);
  }

  draggedPlanId.value = null;
  dragPointer.x = 0;
  dragPointer.y = 0;
  dragOverIndex.value = -1;
  dragPending = false;
  dragActive = false;
}

// ---------- 关闭行为（退出 / 隐藏到托盘） ----------
// 换用新的存储键：旧版本里“记住我的选择”会把 closePrompt 写成 0，
// 导致之后点 X 都直接隐藏到托盘、无法退出；换键后默认恢复为“关闭时询问”。
const closePrompt = ref(localStorage.getItem("closePromptV2") !== "0");
const closeAction = ref(localStorage.getItem("closeAction") || "tray");
watch(closePrompt, (v) => localStorage.setItem("closePromptV2", v ? "1" : "0"));
watch(closeAction, (v) => localStorage.setItem("closeAction", v));

const showCloseDialog = ref(false);
const rememberClose = ref(false);
const appWindow = getCurrentWindow();

async function hideToTray() {
  showCloseDialog.value = false;
  try {
    await appWindow.hide();
    toast(t.value.hiddenToTray);
  } catch (e) {
    console.error(e);
  }
}

async function quitApp() {
  showCloseDialog.value = false;
  try {
    await invoke("quit_app");
  } catch (e) {
    console.error(e);
  }
}

function chooseClose(action) {
  if (rememberClose.value) {
    closePrompt.value = false;
    closeAction.value = action;
  }
  rememberClose.value = false;
  if (action === "tray") hideToTray();
  else quitApp();
}

async function onCloseRequested(event) {
  if (!closePrompt.value) {
    // 不询问：按设置直接执行，避免走 JS 默认的 window.destroy 分支
    event.preventDefault();
    if (closeAction.value === "tray") await hideToTray();
    else await quitApp();
    return;
  }
  event.preventDefault();
  rememberClose.value = false;
  showCloseDialog.value = true;
}

const selectedId = ref(plans.value[0]?.id ?? null);
const selected = computed(
  () => plans.value.find((p) => p.id === selectedId.value) || null,
);
const dirty = ref(false);
const detail = reactive({
  name: "",
  displays: [],
  shortcut: "",
});
const detailDisplaysSorted = computed(() =>
  [...detail.displays].sort(
    (a, b) => Number(!!resolveMonitor(b)) - Number(!!resolveMonitor(a)),
  ),
);

function detailSnapshot(d) {
  return JSON.stringify([d.name, d.displays, d.shortcut]);
}
let savedSnap = "";

function loadDetail(plan) {
  if (!plan) return;
  detail.name = plan.name;
  detail.displays = plan.displays.map((config) => ({ ...config }));
  detail.shortcut = plan.shortcut || "";
  savedSnap = detailSnapshot(detail);
  dirty.value = false;
}
watch(selected, (p) => loadDetail(p), { immediate: true });
watch(monitors, () => {
  migratePlanMonitors();
  if (!selected.value) return;
  if (!dirty.value) loadDetail(selected.value);
});

watch(
  () => detailSnapshot(detail),
  (v) => {
    dirty.value = v !== savedSnap;
  },
);

function saveDetail() {
  const p = selected.value;
  if (!p) return;
  if (!detail.name.trim()) {
    toast(t.value.needName);
    return;
  }
  if (!detail.displays.length) {
    toast(t.value.noPlanDisplays);
    return;
  }
  if (detail.displays.some((config) => !config.width || !config.height)) {
    toast(t.value.notFound);
    return;
  }
  p.name = detail.name.trim();
  p.displays = detail.displays.map((config) => ({ ...config }));
  const first = p.displays[0];
  if (first) {
    p.sourceName = first.sourceName;
    p.monitorId = first.monitorId;
    p.monitorName = first.monitorName;
    p.width = first.width;
    p.height = first.height;
    p.refresh = first.refresh;
    p.hdr = first.hdr;
    p.bits = first.bits;
  }
  p.shortcut = detail.shortcut;
  persistPlans();
  savedSnap = detailSnapshot(detail);
  dirty.value = false;
  toast(t.value.saved);
}

async function applyPlan(plan) {
  if (!plan) return;
  await refreshMonitors(3);
  const resolved = plan.displays
    .map((config) => ({ config, monitor: resolveMonitor(config) }))
    .filter(({ monitor }) => monitor);
  if (!resolved.length) {
    toast(t.value.notFound);
    return;
  }
  try {
    const appliedNames = [];
    const failedNames = [];
    for (const { config, monitor } of resolved) {
      try {
        await invoke("apply_mode", {
          sourceName: monitor.source_name,
          width: config.width,
          height: config.height,
          refresh: config.refresh || 0,
        });
        await invoke("set_hdr", {
          sourceName: monitor.source_name,
          monitorId: monitorIdentity(monitor),
          enable: !!config.hdr,
        }).catch((e) => {
          console.error(`设置 ${monitor.friendly_name} 的 HDR 失败`, e);
        });
        appliedNames.push(
          monitorOptionLabel(monitor, monitors.value.indexOf(monitor)),
        );
      } catch (e) {
        failedNames.push(`${monitor.friendly_name}: ${String(e)}`);
      }
    }
    await refreshMonitors();
    if (!appliedNames.length) {
      toast(failedNames.join("；") || t.value.notFound);
      return;
    }
    const separator = lang.value === "zh" ? "、" : ", ";
    const message = t.value.appliedTo.replace(
      "{names}",
      appliedNames.join(separator),
    );
    toast(
      failedNames.length
        ? message +
            t.value.partialApply.replace(
              "{names}",
              failedNames.join(separator),
            )
        : message,
    );
  } catch (e) {
    toast(String(e));
  }
}

// ---------- 新建方案弹窗 ----------
const showDialog = ref(false);
const dlg = reactive({
  name: "",
  displays: [],
  shortcut: "",
});

async function openNewDialog() {
  showSettings.value = false;
  await refreshMonitors(3);
  dlg.name = "";
  dlg.displays = monitors.value.map(displayConfigForMonitor);
  dlg.shortcut = "";
  showDialog.value = true;
}

function confirmNewPlan() {
  if (!dlg.name.trim()) {
    toast(t.value.needName);
    return;
  }
  if (!dlg.displays.length) {
    toast(t.value.noPlanDisplays);
    return;
  }
  if (dlg.displays.some((config) => !config.width || !config.height)) {
    toast(t.value.notFound);
    return;
  }
  const displays = dlg.displays.map((config) => ({ ...config }));
  const first = displays[0];
  const plan = {
    id: Date.now().toString(36) + Math.random().toString(36).slice(2, 6),
    name: dlg.name.trim(),
    displays,
    sourceName: first.sourceName,
    monitorId: first.monitorId,
    monitorName: first.monitorName,
    width: first.width,
    height: first.height,
    refresh: first.refresh,
    hdr: first.hdr,
    bits: first.bits,
    shortcut: dlg.shortcut,
  };
  plans.value.push(plan);
  persistPlans();
  selectedId.value = plan.id;
  showDialog.value = false;
}

// ---------- 删除确认弹窗（应用内，替代原生 confirm） ----------
const pendingDeleteId = ref(null);
const pendingDeletePlan = computed(
  () => plans.value.find((p) => p.id === pendingDeleteId.value) || null,
);
function askDeletePlan(id) {
  pendingDeleteId.value = id;
}
function cancelDeletePlan() {
  pendingDeleteId.value = null;
}
function confirmDeletePlan() {
  const id = pendingDeleteId.value;
  pendingDeleteId.value = null;
  if (!id) return;
  plans.value = plans.value.filter((p) => p.id !== id);
  persistPlans();
  if (selectedId.value === id) selectedId.value = plans.value[0]?.id ?? null;
}

// ---------- 快捷键捕获（仅生成字符串，实际注册在后端） ----------
const capturing = ref(null); // "cycle" | "plan:{id}"
const capturePreview = ref(""); // 录制过程中实时回显已按下的键位
const MOD_KEYS = new Set(["Control", "Alt", "Shift", "Meta"]);

function keyToken(e) {
  const code = e.code || "";
  if (MOD_KEYS.has(e.key)) return null; // 纯修饰键，继续等待主键
  if (/^Key[A-Z]$/.test(code)) return code.slice(3);
  if (/^Digit[0-9]$/.test(code)) return code.slice(5);
  if (/^F([1-9]|1[0-9]|2[0-4])$/.test(code)) return code;
  const map = {
    Space: "Space",
    Minus: "-",
    Equal: "=",
    BracketLeft: "[",
    BracketRight: "]",
    Backslash: "\\",
    Semicolon: ";",
    Quote: "'",
    Comma: ",",
    Period: ".",
    Slash: "/",
    Backquote: "`",
    Enter: "Enter",
    Tab: "Tab",
    Escape: "Escape",
    Delete: "Delete",
    Insert: "Insert",
    Home: "Home",
    End: "End",
    PageUp: "PageUp",
    PageDown: "PageDown",
    ArrowLeft: "Left",
    ArrowUp: "Up",
    ArrowRight: "Right",
    ArrowDown: "Down",
    Numpad0: "Numpad0",
    Numpad1: "Numpad1",
    Numpad2: "Numpad2",
    Numpad3: "Numpad3",
    Numpad4: "Numpad4",
    Numpad5: "Numpad5",
    Numpad6: "Numpad6",
    Numpad7: "Numpad7",
    Numpad8: "Numpad8",
    Numpad9: "Numpad9",
  };
  return map[code] || null;
}

function comboTaken(combo, exceptTarget) {
  const c = combo.toLowerCase();
  if (
    exceptTarget !== "cycle" &&
    (cycleShortcut.value || "").toLowerCase() === c
  )
    return true;
  if (typeof exceptTarget === "string" && exceptTarget.startsWith("plan:")) {
    const id = exceptTarget.slice(5);
    return plans.value.some(
      (p) => p.id !== id && (p.shortcut || "").toLowerCase() === c,
    );
  }
  return plans.value.some((p) => (p.shortcut || "").toLowerCase() === c);
}

function assignCombo(target, combo) {
  if (comboTaken(combo, target)) {
    toast(t.value.taken);
    return false;
  }
  if (target === "cycle") {
    cycleShortcut.value = combo;
  } else if (target.startsWith("plan:")) {
    if (target === "plan:dlg") {
      dlg.shortcut = combo;
      return true;
    }
    detail.shortcut = combo;
  }
  return true;
}

function modsOf(e) {
  const mods = [];
  if (e.ctrlKey) mods.push("Ctrl");
  if (e.altKey) mods.push("Alt");
  if (e.shiftKey) mods.push("Shift");
  if (e.metaKey) mods.push("Win");
  return mods;
}

function onCaptureKey(e) {
  e.preventDefault();
  e.stopPropagation();
  if (e.key === "Escape") {
    stopCapture();
    return;
  }
  const mods = modsOf(e);
  const main = keyToken(e);
  if (main === null) {
    // 只按了修饰键：实时回显 Ctrl + Alt …
    capturePreview.value = mods.join(" + ");
    return;
  }
  const combo = [...mods, main].join(" + ");
  capturePreview.value = combo;
  if (mods.length === 0) {
    toast(t.value.needMod);
    setTimeout(() => {
      if (capturing.value && capturePreview.value === combo)
        capturePreview.value = "";
    }, 900);
    return;
  }
  if (assignCombo(capturing.value, [...mods, main].join("+"))) stopCapture();
}

function onCaptureKeyUp(e) {
  if (!capturing.value) return;
  const mods = modsOf(e);
  capturePreview.value = mods.length ? mods.join(" + ") : "";
}

function startCapture(target) {
  stopCapture();
  capturing.value = target;
  capturePreview.value = "";
  document.addEventListener("keydown", onCaptureKey, true);
  document.addEventListener("keyup", onCaptureKeyUp, true);
}
function stopCapture() {
  if (capturing.value) {
    document.removeEventListener("keydown", onCaptureKey, true);
    document.removeEventListener("keyup", onCaptureKeyUp, true);
  }
  capturing.value = null;
  capturePreview.value = "";
}
function clearShortcut(target) {
  if (target === "cycle") cycleShortcut.value = "";
  else if (target === "plan:dlg") dlg.shortcut = "";
  else detail.shortcut = "";
}

// ---------- 循环切换由后端直接完成，前端只接收结果事件 ----------

// ---------- Toast ----------
const toastMsg = ref("");
let toastTimer = null;
function toast(msg) {
  toastMsg.value = msg;
  clearTimeout(toastTimer);
  toastTimer = setTimeout(() => (toastMsg.value = ""), 2200);
}

const unlisteners = [];
let monitorPollTimer = null;
onMounted(async () => {
  try {
    unlisteners.push(await appWindow.onCloseRequested(onCloseRequested));
  } catch (e) {
    console.error("注册关闭拦截失败", e);
  }
  applyTheme();
  // Windows 11 启用 Mica 材质；其余系统走实体背景回退
  try {
    if (await invoke("is_windows_11")) {
      document.documentElement.dataset.mica = "1";
    }
  } catch (e) {
    console.error("查询系统版本失败", e);
  }
  autostart.value = await isEnabled().catch(() => false);
  await refreshMonitors(8);
  migratePlanMonitors();
  await scheduleSyncNow();
  // 定期刷新完整列表，以检测运行期间的显示器热插拔。
  monitorPollTimer = setInterval(() => {
    refreshMonitors();
  }, 4000);
  try {
    unlisteners.push(
      await appWindow.onFocusChanged(({ payload }) => {
        if (payload) refreshMonitors();
      }),
    );
  } catch (e) {
    console.error("注册窗口焦点监听失败", e);
  }
  unlisteners.push(
    await listen("plan-applied", async (ev) => {
      const p = ev.payload || {};
      if (p.ok) {
        const separator = lang.value === "zh" ? "、" : ", ";
        const message = t.value.appliedTo.replace(
          "{names}",
          (p.applied || []).join(separator),
        );
        toast(
          p.failed?.length
            ? message +
                t.value.partialApply.replace(
                  "{names}",
                  p.failed.join(separator),
                )
            : message,
        );
      } else {
        toast(String(p.msg));
      }
      if (p.planId) selectedId.value = p.planId;
      if (p.ok) await refreshMonitors();
    }),
  );
});
async function scheduleSyncNow() {
  clearTimeout(syncTimer);
  try {
    await invoke("sync_plans", {
      plans: plans.value.map(planPayload),
      cycleShortcut: cycleShortcut.value || "",
    });
  } catch (e) {
    console.error("sync_plans 失败", e);
  }
}
onUnmounted(() => {
  unlisteners.forEach((f) => f?.());
  clearInterval(monitorPollTimer);
  stopCapture();
});

function planDisplaySummaries(plan) {
  if (!plan.displays.length) return [];
  return plan.displays.map((config) => {
    const monitor = resolveMonitor(config);
    return {
      name: monitor
        ? monitorOptionLabel(monitor, monitors.value.indexOf(monitor))
        : monitorNames.value[config.monitorId]?.trim() ||
          config.monitorName ||
          config.sourceName,
      mode: `${config.width}x${config.height} @ ${config.refresh}${t.value.hzUnit}`,
      online: !!monitor,
    };
  });
}
</script>

<template>
  <div class="app">
    <!-- 顶栏 -->
    <header class="topbar" data-tauri-drag-region>
      <div class="logo">
        <svg
          viewBox="0 0 24 24"
          width="26"
          height="26"
          fill="none"
          stroke="currentColor"
          stroke-width="2"
        >
          <rect x="2" y="4" width="14" height="10" rx="1.5" />
          <rect
            x="8"
            y="9"
            width="14"
            height="10"
            rx="1.5"
            fill="var(--accent)"
            stroke="var(--accent)"
          />
        </svg>
        <span>{{ t.appName }}</span>
      </div>
      <div class="topbar-right">
        <button class="lang-btn" @click="toggleLang">{{ t.langBtn }}</button>
        <button
          class="icon-btn"
          :class="{ active: showSettings }"
          :title="t.settings"
          :aria-label="t.settings"
          @click="toggleSettings"
        >
          <svg
            viewBox="0 0 24 24"
            width="18"
            height="18"
            fill="none"
            stroke="currentColor"
            stroke-width="1.8"
            stroke-linecap="round"
            stroke-linejoin="round"
          >
            <circle cx="12" cy="12" r="3.1" />
            <path
              d="M19.4 15a1.7 1.7 0 0 0 .34 1.87l.06.06a2 2 0 1 1-2.83 2.83l-.06-.06a1.7 1.7 0 0 0-1.87-.34 1.7 1.7 0 0 0-1 1.55V21a2 2 0 1 1-4 0v-.09A1.7 1.7 0 0 0 8.9 19.3a1.7 1.7 0 0 0-1.87.34l-.06.06a2 2 0 1 1-2.83-2.83l.06-.06a1.7 1.7 0 0 0 .34-1.87 1.7 1.7 0 0 0-1.55-1H3a2 2 0 1 1 0-4h.09A1.7 1.7 0 0 0 4.7 8.9a1.7 1.7 0 0 0-.34-1.87l-.06-.06a2 2 0 1 1 2.83-2.83l.06.06a1.7 1.7 0 0 0 1.87.34H9a1.7 1.7 0 0 0 1-1.55V3a2 2 0 1 1 4 0v.09a1.7 1.7 0 0 0 1 1.55 1.7 1.7 0 0 0 1.87-.34l.06-.06a2 2 0 1 1 2.83 2.83l-.06.06a1.7 1.7 0 0 0-.34 1.87V9a1.7 1.7 0 0 0 1.55 1H21a2 2 0 1 1 0 4h-.09a1.7 1.7 0 0 0-1.55 1z"
            />
          </svg>
        </button>
      </div>
    </header>

    <div class="body">
      <!-- 左侧：方案列表 -->
      <aside class="sidebar">
        <div class="sidebar-head">
          <div class="sidebar-title">
            <span class="section-title">{{ t.plans }}</span>
            <span class="monitor-count">{{ connectedMonitorSummary }}</span>
          </div>
          <button class="btn primary sm" @click="openNewDialog">
            + {{ t.newPlan }}
          </button>
        </div>
        <div class="plan-list">
          <div
            v-for="(p, index) in plans"
            :key="p.id"
            class="plan-card"
            :class="{
              active: p.id === selectedId,
              dragging: p.id === draggedPlanId,
              'drop-over':
                draggedPlanId !== null &&
                dragOverIndex === index &&
                draggedPlanId !== p.id,
            }"
            @pointerdown="onCardPointerDown($event, p)"
          >
            <div class="plan-card-top">
              <span class="plan-name">{{ p.name }}</span>
              <span
                class="hdr-badge"
                :class="{ on: p.displays.some((display) => display.hdr) }"
                >HDR</span
              >
            </div>
            <div v-if="!p.displays.length" class="plan-display-empty">
              {{ t.noPlanDisplays }}
            </div>
            <div v-else class="plan-displays">
              <div
                v-for="(display, index) in planDisplaySummaries(p)"
                :key="p.displays[index].monitorId || p.displays[index].sourceName"
                class="plan-display-line"
                :class="{ offline: !display.online }"
              >
                <span class="plan-display-name">{{ display.name }}</span>
                <span class="plan-display-mode">{{ display.mode }}</span>
              </div>
            </div>
            <div class="plan-actions">
              <div class="plan-primary-actions">
                <button class="btn ghost xs" @click.stop="applyPlan(p)">
                  {{ t.apply }}
                </button>
                <button
                  class="btn ghost xs danger"
                  @click.stop="askDeletePlan(p.id)"
                >
                  {{ t.delete }}
                </button>
              </div>
              <div class="plan-reorder">
                <button
                  class="btn ghost xs reorder-btn"
                  :title="t.moveUp"
                  :aria-label="t.moveUp"
                  :disabled="plans[0] === p"
                  @click.stop="movePlan(p.id, -1)"
                >
                  ↑
                </button>
                <button
                  class="btn ghost xs reorder-btn"
                  :title="t.moveDown"
                  :aria-label="t.moveDown"
                  :disabled="plans[plans.length - 1] === p"
                  @click.stop="movePlan(p.id, 1)"
                >
                  ↓
                </button>
              </div>
            </div>
          </div>
          <div v-if="plans.length === 0" class="empty">{{ t.noPlans }}</div>
        </div>
        <div class="shortcut-tip">{{ t.trayTip }}</div>
      </aside>

      <!-- 右侧：设置面板 -->
      <main v-if="showSettings" class="detail settings-pane">
        <div class="detail-head">
          <span class="section-title">{{ t.settings }}</span>
          <span class="spacer"></span>
          <button class="btn ghost sm" @click="showSettings = false">
            {{ t.back }}
          </button>
        </div>

        <section class="settings-group">
          <div class="settings-group-title">{{ t.appearance }}</div>
          <div class="settings-row">
            <div class="settings-text">
              <div class="settings-name">{{ t.dark }}</div>
              <div class="settings-desc">{{ t.darkDesc }}</div>
            </div>
            <label class="switch">
              <input
                type="checkbox"
                :checked="dark"
                @change="setDark($event.target.checked)"
              />
              <span class="track"><span class="thumb"></span></span>
            </label>
          </div>
        </section>

        <section class="settings-group">
          <div class="settings-group-title">{{ t.startup }}</div>
          <div class="settings-row">
            <div class="settings-text">
              <div class="settings-name">{{ t.autostart }}</div>
              <div class="settings-desc">{{ t.autostartDesc }}</div>
            </div>
            <label class="switch">
              <input
                type="checkbox"
                :checked="autostart"
                :disabled="autostartBusy"
                @change="toggleAutostart($event.target.checked)"
              />
              <span class="track"><span class="thumb"></span></span>
            </label>
          </div>
          <div class="settings-status" :class="autostartStatusKind">
            <span class="status-dot"></span>
            <span>{{ autostartStatus }}</span>
          </div>
        </section>

        <section class="settings-group">
          <div class="settings-group-title">{{ t.shortcutSection }}</div>
          <div class="settings-row">
            <div class="settings-text">
              <div class="settings-name">{{ t.cycleShortcut }}</div>
              <div class="settings-desc">{{ t.cycleDesc }}</div>
            </div>
            <div class="settings-inline">
              <button
                class="kbd-btn"
                :class="{ capturing: capturing === 'cycle' }"
                :title="capturing === 'cycle' ? t.pressKey : t.bind"
                @click="
                  capturing === 'cycle' ? stopCapture() : startCapture('cycle')
                "
              >
                {{
                  capturing === "cycle"
                    ? capturePreview || t.pressKey
                    : cycleShortcut || t.bind
                }}
              </button>
              <button
                v-if="cycleShortcut"
                class="btn ghost xs danger"
                @click="clearShortcut('cycle')"
              >
                {{ t.unbind }}
              </button>
            </div>
          </div>
          <div class="settings-hint">
            {{ t.shortcutDesc
            }}<template v-if="capturing"> · {{ t.escHint }}</template>
          </div>
        </section>

        <section class="settings-group">
          <div class="settings-group-title">{{ t.windowSection }}</div>
          <div class="settings-row">
            <div class="settings-text">
              <div class="settings-name">{{ t.closePrompt }}</div>
              <div class="settings-desc">{{ t.closePromptDesc }}</div>
            </div>
            <label class="switch">
              <input type="checkbox" v-model="closePrompt" />
              <span class="track"><span class="thumb"></span></span>
            </label>
          </div>
          <div class="settings-row" v-if="!closePrompt">
            <div class="settings-text">
              <div class="settings-name">{{ t.closeActionWhenOff }}</div>
            </div>
            <div class="seg">
              <button
                class="seg-item"
                :class="{ active: closeAction === 'tray' }"
                @click="closeAction = 'tray'"
              >
                {{ t.closeTray }}
              </button>
              <button
                class="seg-item"
                :class="{ active: closeAction === 'exit' }"
                @click="closeAction = 'exit'"
              >
                {{ t.closeExit }}
              </button>
            </div>
          </div>
        </section>
      </main>

      <main v-else class="detail">
        <template v-if="selected">
          <div class="detail-head">
            <span class="section-title">{{ t.edit }}</span>
            <span v-if="dirty" class="dirty-dot" :title="t.unsaved"
              >● {{ t.unsaved }}</span
            >
          </div>

          <div class="field">
            <label>{{ t.planName }}</label>
            <input v-model="detail.name" class="input" />
          </div>

          <div class="field">
            <div class="field-label-row">
              <label>{{ t.monitorsInPlan }}</label>
              <span class="monitor-count">{{ connectedMonitorSummary }}</span>
            </div>
            <select
              class="input"
              :disabled="!availableMonitors(detail.displays).length"
              @change="addMonitorFromSelect(detail.displays, $event)"
            >
              <option value="">{{ t.addMonitor }}</option>
              <option
                v-for="(m, index) in availableMonitors(detail.displays)"
                :key="monitorIdentity(m)"
                :value="monitorIdentity(m)"
              >
                {{ monitorOptionLabel(m, index) }}
              </option>
            </select>
          </div>

          <div v-if="!detail.displays.length" class="empty display-empty">
            {{ t.noPlanDisplays }}
          </div>
          <div class="display-config-list">
            <section
              v-for="(config, index) in detailDisplaysSorted"
              :key="config.monitorId || config.sourceName || index"
              class="display-config"
              :class="{ disconnected: !resolveMonitor(config) }"
            >
              <div class="display-config-head">
                <strong>{{ displayConfigName(config) }}</strong>
                <div class="display-config-actions">
                  <button
                    v-if="resolveMonitor(config)"
                    class="btn ghost xs"
                    @click="openMonitorRename(config)"
                  >
                    {{ t.renameMonitor }}
                  </button>
                  <button
                    class="btn ghost xs danger"
                    @click="removeMonitorConfig(detail.displays, config)"
                  >
                    {{ t.removeMonitor }}
                  </button>
                </div>
              </div>
              <div class="field">
                <label>{{ t.monitor }}</label>
                <select
                  v-model="config.monitorId"
                  class="input"
                  :disabled="!monitors.length"
                  @change="onConfigMonitorChange(config)"
                >
                  <option
                    v-if="config.monitorId && !resolveMonitor(config)"
                    :value="config.monitorId"
                    disabled
                  >
                    {{ displayConfigName(config) }}
                  </option>
                  <option
                    v-for="(m, monitorIndex) in monitorOptionsForConfig(
                      config,
                      detail.displays,
                    )"
                    :key="monitorIdentity(m)"
                    :value="monitorIdentity(m)"
                  >
                    {{ monitorOptionLabel(m, monitorIndex) }}
                  </option>
                </select>
              </div>
              <div class="grid2">
                <div class="field">
                  <label>{{ t.resolution }}</label>
                  <select
                    class="input"
                    :value="`${config.width}x${config.height}`"
                    :disabled="!resolveMonitor(config)"
                    @change="setConfigResolution(config, $event.target.value)"
                  >
                    <option
                      v-for="r in resolutions(config.sourceName)"
                      :key="r.w + 'x' + r.h"
                      :value="r.w + 'x' + r.h"
                    >
                      {{ r.w }} × {{ r.h
                      }}<template
                        v-if="
                          displayCurrentResolution(config) ===
                          r.w + 'x' + r.h
                        "
                      >
                        · {{ t.current }}</template
                      >
                    </option>
                  </select>
                </div>
                <div class="field">
                  <label>{{ t.refresh }}</label>
                  <select
                    v-model.number="config.refresh"
                    class="input"
                    :disabled="!resolveMonitor(config)"
                    @change="onConfigRefreshChange(config)"
                  >
                    <option
                      v-for="r in refreshes(
                        config.sourceName,
                        `${config.width}x${config.height}`,
                      )"
                      :key="r"
                      :value="r"
                    >
                      {{ r }} {{ t.hzUnit }}
                    </option>
                  </select>
                </div>
              </div>
              <div class="grid2">
                <div class="field inline">
                  <label>{{ t.hdr }}</label>
                  <label class="switch">
                    <input
                      type="checkbox"
                      v-model="config.hdr"
                      :disabled="!resolveMonitor(config)?.hdr_supported"
                    />
                    <span class="track"><span class="thumb"></span></span>
                    <span class="switch-label dim">
                      {{
                        resolveMonitor(config)?.hdr_supported
                          ? config.hdr
                            ? t.hdrOn
                            : t.hdrOff
                          : t.hdrUnsupported
                      }}
                    </span>
                  </label>
                </div>
                <div class="field inline">
                  <label>{{ t.bits }}</label>
                  <span class="static-value"
                    >{{ config.bits }} {{ t.bitsUnit }}</span
                  >
                </div>
              </div>
            </section>
          </div>

          <div class="grid2">
            <div class="field">
              <label>{{ t.shortcut }}</label>
              <div class="kbd-row">
                <button
                  class="kbd-btn"
                  :class="{ capturing: capturing === 'plan:' + selectedId }"
                  @click="
                    capturing === 'plan:' + selectedId
                      ? stopCapture()
                      : startCapture('plan:' + selectedId)
                  "
                >
                  {{
                    capturing === "plan:" + selectedId
                      ? capturePreview || t.pressKey
                      : detail.shortcut || t.bind
                  }}
                </button>
                <button
                  v-if="detail.shortcut"
                  class="btn ghost xs danger"
                  @click="clearShortcut('plan')"
                >
                  {{ t.unbind }}
                </button>
              </div>
            </div>
          </div>

          <div class="detail-actions">
            <button class="btn ghost" @click="askDeletePlan(selected.id)">
              {{ t.delete }}
            </button>
            <span class="spacer"></span>
            <button
              v-if="dirty"
              class="btn ghost"
              @click="loadDetail(selected)"
            >
              {{ t.cancel }}
            </button>
            <button class="btn" @click="saveDetail">{{ t.save }}</button>
            <button class="btn primary" @click="applyPlan(selected)">
              {{ t.apply }}
            </button>
          </div>
        </template>
        <div v-else class="empty detail-empty">{{ t.detailEmpty }}</div>
      </main>
    </div>

    <!-- 新建方案弹窗 -->
    <div class="modal-mask" v-if="showDialog" @click.self="showDialog = false">
      <div class="modal">
        <h3>{{ t.newPlanTitle }}</h3>
        <div class="field">
          <label>{{ t.planName }}</label>
          <input
            v-model="dlg.name"
            class="input"
            :placeholder="t.namePlaceholder"
            @keyup.enter="confirmNewPlan"
          />
        </div>
        <div class="field">
          <div class="field-label-row">
            <label>{{ t.monitorsInPlan }}</label>
            <span class="monitor-count">{{ connectedMonitorSummary }}</span>
          </div>
          <select
            class="input"
            :disabled="!availableMonitors(dlg.displays).length"
            @change="addMonitorFromSelect(dlg.displays, $event)"
          >
            <option value="">{{ t.addMonitor }}</option>
            <option
              v-for="(m, index) in availableMonitors(dlg.displays)"
              :key="monitorIdentity(m)"
              :value="monitorIdentity(m)"
            >
              {{ monitorOptionLabel(m, index) }}
            </option>
          </select>
        </div>

        <div v-if="!dlg.displays.length" class="empty display-empty">
          {{ monitors.length ? t.noPlanDisplays : t.noMonitors }}
        </div>
        <div class="display-config-list">
          <section
            v-for="(config, index) in dlg.displays"
            :key="config.monitorId || config.sourceName || index"
            class="display-config"
          >
            <div class="display-config-head">
              <strong>{{ displayConfigName(config) }}</strong>
              <div class="display-config-actions">
                <button
                  v-if="resolveMonitor(config)"
                  class="btn ghost xs"
                  @click="openMonitorRename(config)"
                >
                  {{ t.renameMonitor }}
                </button>
                <button
                  class="btn ghost xs danger"
                  @click="removeMonitorConfig(dlg.displays, config)"
                >
                  {{ t.removeMonitor }}
                </button>
              </div>
            </div>
            <div class="grid2">
              <div class="field">
                <label>{{ t.resolution }}</label>
                <select
                  class="input"
                  :value="`${config.width}x${config.height}`"
                  :disabled="!resolveMonitor(config)"
                  @change="setConfigResolution(config, $event.target.value)"
                >
                  <option
                    v-for="r in resolutions(config.sourceName)"
                    :key="r.w + 'x' + r.h"
                    :value="r.w + 'x' + r.h"
                  >
                    {{ r.w }} × {{ r.h
                    }}<template
                      v-if="
                        displayCurrentResolution(config) === r.w + 'x' + r.h
                      "
                    >
                      · {{ t.current }}</template
                    >
                  </option>
                </select>
              </div>
              <div class="field">
                <label>{{ t.refresh }}</label>
                <select
                  v-model.number="config.refresh"
                  class="input"
                  :disabled="!resolveMonitor(config)"
                  @change="onConfigRefreshChange(config)"
                >
                  <option
                    v-for="r in refreshes(
                      config.sourceName,
                      `${config.width}x${config.height}`,
                    )"
                    :key="r"
                    :value="r"
                  >
                    {{ r }} {{ t.hzUnit }}
                  </option>
                </select>
              </div>
            </div>
            <div class="grid2">
              <div class="field">
                <label>{{ t.hdr }}</label>
                <label class="switch">
                  <input
                    type="checkbox"
                    v-model="config.hdr"
                    :disabled="!resolveMonitor(config)?.hdr_supported"
                  />
                  <span class="track"><span class="thumb"></span></span>
                  <span class="switch-label dim">
                    {{
                      resolveMonitor(config)?.hdr_supported
                        ? config.hdr
                          ? t.hdrOn
                          : t.hdrOff
                        : t.hdrUnsupported
                    }}
                  </span>
                </label>
              </div>
              <div class="field inline">
                <label>{{ t.bits }}</label>
                <span class="static-value"
                  >{{ config.bits }} {{ t.bitsUnit }}</span
                >
              </div>
            </div>
          </section>
        </div>

        <div class="field">
          <label>{{ t.shortcut }}</label>
          <div class="kbd-row">
            <button
              class="kbd-btn"
              :class="{ capturing: capturing === 'plan:dlg' }"
              @click="
                capturing === 'plan:dlg'
                  ? stopCapture()
                  : startCapture('plan:dlg')
              "
            >
              {{
                capturing === "plan:dlg"
                  ? capturePreview || t.pressKey
                  : dlg.shortcut || t.bind
              }}
            </button>
            <button
              v-if="dlg.shortcut"
              class="btn ghost xs danger"
              @click="clearShortcut('plan:dlg')"
            >
              {{ t.unbind }}
            </button>
          </div>
        </div>
        <div class="modal-actions">
          <button class="btn ghost" @click="showDialog = false">
            {{ t.cancel }}
          </button>
          <button
            class="btn primary"
            :disabled="!dlg.displays.length"
            @click="confirmNewPlan"
          >
            {{ t.confirm }}
          </button>
        </div>
      </div>
    </div>

    <div
      class="modal-mask"
      v-if="showMonitorRenameDialog"
      @click.self="showMonitorRenameDialog = false"
    >
      <div class="modal confirm-modal">
        <h3>{{ t.monitorNameTitle }}</h3>
        <p class="modal-text">
          {{ monitorById(renameMonitorId)?.friendly_name || renameMonitorId }}
        </p>
        <p class="modal-hint">{{ t.monitorNameHint }}</p>
        <input
          v-model="renameMonitorValue"
          class="input"
          :placeholder="t.monitorNamePlaceholder"
          @keyup.enter="saveMonitorName"
        />
        <div class="modal-actions">
          <button
            class="btn ghost"
            @click="showMonitorRenameDialog = false"
          >
            {{ t.cancel }}
          </button>
          <button class="btn primary" @click="saveMonitorName">
            {{ t.save }}
          </button>
        </div>
      </div>
    </div>

    <!-- 删除方案确认弹窗 -->
    <div
      class="modal-mask"
      v-if="pendingDeleteId"
      @click.self="cancelDeletePlan"
    >
      <div class="modal confirm-modal">
        <div class="confirm-icon">
          <svg
            viewBox="0 0 24 24"
            width="22"
            height="22"
            fill="none"
            stroke="currentColor"
            stroke-width="1.8"
            stroke-linecap="round"
            stroke-linejoin="round"
          >
            <path d="M3 6h18" />
            <path d="M8 6V4h8v2" />
            <path d="M19 6l-1 14H6L5 6" />
            <path d="M10 11v6" />
            <path d="M14 11v6" />
          </svg>
        </div>
        <h3>{{ t.deleteTitle }}</h3>
        <p class="modal-text">{{ t.confirmDelete }}</p>
        <p class="confirm-target" v-if="pendingDeletePlan">
          {{ pendingDeletePlan.name }}
        </p>
        <p class="modal-hint">{{ t.deleteHint }}</p>
        <div class="modal-actions confirm-actions">
          <button class="btn ghost" @click="cancelDeletePlan">
            {{ t.cancel }}
          </button>
          <button class="btn danger-fill" @click="confirmDeletePlan">
            {{ t.delete }}
          </button>
        </div>
      </div>
    </div>

    <!-- 关闭确认弹窗 -->
    <div class="modal-mask" v-if="showCloseDialog">
      <div class="modal close-modal">
        <h3>{{ t.closeTitle }}</h3>
        <p class="modal-text">{{ t.closeText }}</p>
        <label class="check-row">
          <input type="checkbox" v-model="rememberClose" />
          <span>{{ t.remember }}</span>
        </label>
        <div class="modal-hint">{{ t.rememberHint }}</div>
        <div class="modal-actions">
          <button class="btn ghost" @click="chooseClose('exit')">
            {{ t.quitApp }}
          </button>
          <button class="btn primary" @click="chooseClose('tray')">
            {{ t.hideToTray }}
          </button>
        </div>
      </div>
    </div>

    <transition name="toast">
      <div class="toast" v-if="toastMsg">{{ toastMsg }}</div>
    </transition>

    <!-- 拖拽幽灵：跟随鼠标移动 -->
    <div
      v-if="draggedPlanId && dragActive"
      class="drag-ghost"
      :style="{ left: dragPointer.x + 'px', top: dragPointer.y + 'px' }"
    >
      {{ draggedPlan?.name }}
    </div>
  </div>
</template>

<style>
/* ============ WinUI 3 设计令牌 ============ */
:root {
  color-scheme: light;

  /* 字体（Segoe UI Variable 优先） */
  --font:
    "Segoe UI Variable Text", "Segoe UI", "Microsoft YaHei UI", system-ui,
    sans-serif;
  --font-display:
    "Segoe UI Variable Display", "Segoe UI", "Microsoft YaHei UI", system-ui,
    sans-serif;

  /* 强调色：跟随系统主题色（不支持时回退为固定值） */
  --accent: #0067c0;
  --accent-text: #ffffff;
  --accent-subtle: rgba(0, 103, 192, 0.1);

  /* 文本 */
  --text: #1b1b1b;
  --text-2: #5d5d5d;
  --text-3: #8a8a8a;

  /* 表面填充 */
  --bg: #f3f3f3;
  --card: #ffffff;
  --card-hover: #f9f9f9;
  --card-pressed: #f0f0f0;
  --subtle: rgba(0, 0, 0, 0.04);
  --border: #e5e5e5;
  --border-strong: #d1d1d1;

  /* 语义色 */
  --danger: #c42b1c;
  --warning: #e8a33d;
  --success: #2ea043;

  /* 圆角：控件 4px，表面 8px */
  --radius-control: 4px;
  --radius-surface: 8px;
  --radius: 8px; /* 兼容旧引用 */

  /* 动效时长与缓动（WinUI 常用 83ms / 167ms） */
  --dur-fast: 83ms;
  --dur: 167ms;
  --ease: cubic-bezier(0.2, 0, 0, 1);

  /* 阴影层级 */
  --shadow: 0 1px 2px rgba(0, 0, 0, 0.06), 0 4px 16px rgba(0, 0, 0, 0.06);
  --shadow-dialog: 0 8px 32px rgba(0, 0, 0, 0.25);
}

:root[data-theme="dark"] {
  color-scheme: dark;
  --accent: #60cdff;
  --accent-text: #003a5e;
  --accent-subtle: rgba(96, 205, 255, 0.12);
  --text: #ffffff;
  --text-2: #a0a0a0;
  --text-3: #6b6b6b;
  --bg: #202020;
  --card: #2c2c2c;
  --card-hover: #333333;
  --card-pressed: #3d3d3d;
  --subtle: rgba(255, 255, 255, 0.06);
  --border: #3d3d3d;
  --border-strong: #4a4a4a;
  --danger: #ff6b6b;
  --warning: #e8a33d;
  --success: #3fb950;
  --shadow: 0 1px 2px rgba(0, 0, 0, 0.3), 0 4px 16px rgba(0, 0, 0, 0.3);
  --shadow-dialog: 0 8px 32px rgba(0, 0, 0, 0.55);
}

/* 跟随系统主题色（WebView2 / Chromium 122+ 支持 AccentColor 系统色） */
@supports (color: AccentColor) {
  :root {
    --accent: AccentColor;
    --accent-text: AccentColorText;
    --accent-subtle: color-mix(in srgb, AccentColor 12%, transparent);
  }
  :root[data-theme="dark"] {
    --accent-subtle: color-mix(in srgb, AccentColor 14%, transparent);
  }
}

/* Mica 背景跟随系统主题；不一致时使用不透明表面，避免颜色透底 */
@media (prefers-color-scheme: light) {
  html[data-mica][data-theme="light"] {
    --bg: transparent;
    --card: rgba(255, 255, 255, 0.72);
    --card-hover: rgba(255, 255, 255, 0.88);
    --card-pressed: rgba(255, 255, 255, 1);
    --subtle: rgba(0, 0, 0, 0.05);
    --border: rgba(0, 0, 0, 0.08);
    --border-strong: rgba(0, 0, 0, 0.16);
  }
}
@media (prefers-color-scheme: dark) {
  html[data-mica][data-theme="dark"] {
    --bg: transparent;
    --card: rgba(44, 44, 44, 0.72);
    --card-hover: rgba(44, 44, 44, 0.88);
    --card-pressed: rgba(44, 44, 44, 1);
    --subtle: rgba(255, 255, 255, 0.06);
    --border: rgba(255, 255, 255, 0.08);
    --border-strong: rgba(255, 255, 255, 0.16);
  }
}

* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}
html,
body,
#app {
  height: 100%;
}
body {
  font-family: var(--font);
  font-size: 14px;
  color: var(--text);
  background: var(--bg);
  overflow: hidden;
  -webkit-font-smoothing: antialiased;
}

.app {
  display: flex;
  flex-direction: column;
  height: 100%;
}

/* ============ 顶栏 ============ */
.topbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  height: 52px;
  padding: 0 16px;
  background: var(--card);
  border-bottom: 1px solid var(--border);
  -webkit-user-select: none;
  user-select: none;
  flex-shrink: 0;
}
.logo {
  display: flex;
  align-items: center;
  gap: 10px;
  font-weight: 600;
  font-size: 15px;
}
.logo svg {
  color: var(--accent);
}
.topbar-right {
  display: flex;
  align-items: center;
  gap: 18px;
}

/* 开关 */
.switch {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  cursor: pointer;
}
.switch input {
  position: absolute;
  opacity: 0;
  pointer-events: none;
}
.switch .track {
  width: 40px;
  height: 20px;
  border-radius: 999px;
  background: transparent;
  border: 1px solid var(--text-2);
  position: relative;
  transition:
    background 0.15s,
    border-color 0.15s;
  flex-shrink: 0;
}
.switch .thumb {
  position: absolute;
  left: 3px;
  top: 50%;
  transform: translateY(-50%);
  width: 12px;
  height: 12px;
  border-radius: 50%;
  background: var(--text-2);
  transition: all 0.15s;
}
.switch input:checked + .track {
  background: var(--accent);
  border-color: var(--accent);
}
.switch input:checked + .track .thumb {
  left: 23px;
  width: 14px;
  height: 14px;
  background: var(--accent-text);
}
.switch input:disabled + .track {
  opacity: 0.4;
}
.switch-label {
  font-size: 13px;
  color: var(--text);
}
.switch-label.dim {
  color: var(--text-2);
}

.lang-btn {
  border: 1px solid var(--border-strong);
  background: var(--card);
  color: var(--text);
  border-radius: 4px;
  padding: 5px 10px;
  font-size: 12px;
  cursor: pointer;
  font-family: var(--font);
}
.lang-btn:hover {
  background: var(--card-hover);
}
.display-config.disconnected {
  border-color: rgba(196, 43, 28, 0.45);
  background: rgba(196, 43, 28, 0.08);
}
.display-config.disconnected .display-config-head strong {
  color: var(--danger);
}

.icon-btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 32px;
  height: 32px;
  border-radius: 4px;
  border: 1px solid transparent;
  background: transparent;
  color: var(--text);
  cursor: pointer;
  transition:
    background 0.12s,
    color 0.12s,
    border-color 0.12s;
}
.icon-btn:hover {
  background: var(--card-hover);
  border-color: var(--border);
}
.icon-btn.active {
  color: var(--accent);
  border-color: var(--accent);
}

/* ============ 主体布局 ============ */
.body {
  display: flex;
  flex: 1;
  min-height: 0;
}

/* ============ 左侧 ============ */
.sidebar {
  width: 320px;
  flex-shrink: 0;
  display: flex;
  flex-direction: column;
  border-right: 1px solid var(--border);
  background: var(--card);
  padding: 14px;
  gap: 10px;
  min-height: 0;
}
.sidebar-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
}
.sidebar-title {
  display: flex;
  flex-direction: column;
  gap: 3px;
  min-width: 0;
}
.monitor-count {
  align-self: flex-start;
  color: var(--text-2);
  font-size: 11px;
  line-height: 1.4;
}
.section-title {
  font-size: 15px;
  font-weight: 600;
}
.plan-list {
  flex: 1;
  overflow-y: auto;
  display: flex;
  flex-direction: column;
  gap: 10px;
  padding-right: 2px;
}
.plan-card {
  border: 1px solid var(--border);
  border-radius: var(--radius);
  background: var(--card);
  padding: 12px 14px;
  cursor: grab;
  -webkit-user-select: none;
  user-select: none;
  transition:
    border-color 0.15s,
    background 0.15s;
  box-shadow: var(--shadow);
}
.plan-card:active {
  cursor: grabbing;
}
.plan-card.dragging {
  opacity: 0.4;
}
.plan-card.drop-over {
  border-color: var(--accent);
  background: var(--accent-subtle);
}
.plan-card:hover {
  background: var(--card-hover);
}
.plan-card.active {
  border-color: var(--accent);
  border-width: 2px;
  padding: 11px 13px;
}
.plan-card-top {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
}
.plan-name {
  font-weight: 600;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.hdr-badge {
  font-size: 10px;
  padding: 2px 6px;
  border-radius: 4px;
  background: var(--border);
  color: var(--text-2);
  flex-shrink: 0;
}
.hdr-badge.on {
  background: var(--accent);
  color: var(--accent-text);
}
.plan-displays {
  display: flex;
  flex-direction: column;
  gap: 5px;
  margin-top: 8px;
}
.plan-display-line {
  display: flex;
  align-items: baseline;
  justify-content: space-between;
  gap: 8px;
  font-size: 11px;
  line-height: 1.4;
}
.plan-display-name {
  min-width: 0;
  color: var(--text-2);
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.plan-display-mode {
  flex-shrink: 0;
  color: var(--text);
  font-variant-numeric: tabular-nums;
}
.plan-display-line.offline .plan-display-name {
  color: var(--danger);
}
.plan-display-empty {
  margin-top: 8px;
  color: var(--text-2);
  font-size: 11px;
}
.plan-sub {
  font-size: 12px;
  color: var(--text-2);
  margin-top: 4px;
  line-height: 1.4;
  overflow-wrap: anywhere;
}
.display-config-list {
  display: flex;
  flex-direction: column;
  gap: 12px;
}
.display-config {
  display: flex;
  flex-direction: column;
  gap: 12px;
  padding: 14px;
  border: 1px solid var(--border);
  border-radius: var(--radius);
  background: var(--card-hover);
}
.display-config-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
}
.display-config-head strong {
  min-width: 0;
  font-size: 13px;
  overflow-wrap: anywhere;
}
.display-config-actions {
  display: flex;
  flex-shrink: 0;
  gap: 6px;
}
.display-empty {
  padding: 14px 10px;
}
.plan-actions {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 6px;
  margin-top: 10px;
}
.plan-primary-actions,
.plan-reorder {
  display: flex;
  align-items: center;
  gap: 6px;
}
.reorder-btn {
  min-width: 26px;
  padding: 2px 6px !important;
}
.btn:disabled {
  opacity: 0.45;
  cursor: default;
}
.shortcut-tip {
  font-size: 11px;
  color: var(--text-2);
  text-align: center;
  padding: 4px 0;
  flex-shrink: 0;
}

/* ============ 设置面板 ============ */
.settings-pane {
  gap: 14px;
}
.settings-group {
  border: 1px solid var(--border);
  border-radius: var(--radius);
  background: var(--card);
  box-shadow: var(--shadow);
  overflow: hidden;
  flex-shrink: 0;
}
.settings-group-title {
  font-size: 12px;
  font-weight: 600;
  color: var(--text-2);
  padding: 12px 16px 8px;
  letter-spacing: 0.3px;
}
.settings-row {
  display: flex;
  align-items: center;
  gap: 18px;
  padding: 10px 16px;
  border-top: 1px solid var(--border);
}
.settings-group-title + .settings-row {
  border-top: none;
}
.settings-text {
  flex: 1;
  min-width: 0;
}
.settings-name {
  font-size: 14px;
}
.settings-desc {
  font-size: 12px;
  color: var(--text-2);
  margin-top: 3px;
}
.settings-inline {
  display: flex;
  align-items: center;
  gap: 8px;
  flex-shrink: 0;
}
.settings-hint {
  font-size: 12px;
  color: var(--text-2);
  padding: 0 16px 12px;
}
.settings-status {
  display: flex;
  align-items: center;
  gap: 7px;
  font-size: 12px;
  color: var(--text-2);
  padding: 0 16px 12px;
}
.status-dot {
  width: 7px;
  height: 7px;
  border-radius: 50%;
  background: currentColor;
  flex-shrink: 0;
}
.settings-status.ok {
  color: #2ea043;
}
.settings-status.error {
  color: var(--danger);
}
.settings-status.pending {
  color: #d29922;
}

/* 分段选择 */
.seg {
  display: inline-flex;
  border: 1px solid var(--border-strong);
  border-radius: 4px;
  overflow: hidden;
  flex-shrink: 0;
}
.seg-item {
  font-family: var(--font);
  font-size: 12px;
  padding: 6px 12px;
  border: none;
  background: var(--card);
  color: var(--text-2);
  cursor: pointer;
}
.seg-item + .seg-item {
  border-left: 1px solid var(--border-strong);
}
.seg-item:hover {
  background: var(--card-hover);
}
.seg-item.active {
  background: var(--accent);
  color: var(--accent-text);
}
.kbd-row {
  display: flex;
  align-items: center;
  gap: 8px;
}
.kbd-btn {
  font-family: "Consolas", "Cascadia Mono", var(--font);
  font-size: 12px;
  color: var(--text);
  background: var(--card);
  border: 1px solid var(--border-strong);
  border-bottom-width: 2px;
  border-radius: 4px;
  padding: 6px 10px;
  cursor: pointer;
  min-width: 96px;
  text-align: center;
  transition:
    border-color 0.12s,
    background 0.12s;
}
.kbd-btn:hover {
  background: var(--card-hover);
}
.kbd-btn.capturing {
  border-color: var(--accent);
  color: var(--accent);
}

/* ============ 右侧详情 ============ */
.detail {
  flex: 1;
  min-width: 0;
  padding: 22px 28px;
  overflow-y: auto;
  display: flex;
  flex-direction: column;
  gap: 18px;
}
.detail-head {
  display: flex;
  align-items: center;
  gap: 12px;
}
.dirty-dot {
  font-size: 12px;
  color: #e8a33d;
}
.detail-empty {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
}
.grid2 {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 18px;
}
.field {
  display: flex;
  flex-direction: column;
  gap: 6px;
}
.field-label-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
}
.field:not(.inline) > .switch {
  align-self: flex-start;
}
.field.inline {
  flex-direction: row;
  align-items: center;
  gap: 14px;
}
.field label {
  font-size: 13px;
  color: var(--text-2);
}
.static-value {
  font-size: 14px;
}
.hdr-state {
  font-size: 12px;
  color: var(--text-2);
}

.input {
  font-family: var(--font);
  font-size: 14px;
  color: var(--text);
  background: var(--card);
  border: 1px solid var(--border-strong);
  border-bottom-width: 2px;
  border-radius: 4px;
  padding: 7px 10px;
  outline: none;
  transition: border-color 0.12s;
  width: 100%;
}
.input:focus {
  border-color: var(--accent);
}
select.input {
  cursor: pointer;
}

.detail-actions {
  display: flex;
  gap: 10px;
  align-items: center;
  margin-top: auto;
  padding-top: 18px;
}
.spacer {
  flex: 1;
}

/* ============ 按钮 ============ */
.btn {
  font-family: var(--font);
  font-size: 14px;
  padding: 7px 18px;
  border-radius: 4px;
  cursor: pointer;
  border: 1px solid var(--border-strong);
  background: var(--card);
  color: var(--text);
  transition:
    background 0.12s,
    border-color 0.12s;
}
.btn:hover {
  background: var(--card-hover);
}
.btn.primary {
  background: var(--accent);
  border-color: var(--accent);
  color: var(--accent-text);
}
.btn.primary:hover {
  background: var(--accent);
  border-color: var(--accent);
  filter: brightness(1.07) saturate(1.08);
}
.btn.ghost {
  border-color: transparent;
  background: transparent;
}
.btn.ghost:hover {
  background: var(--card-hover);
}
.btn.danger {
  color: var(--danger);
}
.btn.danger-fill {
  background: var(--danger);
  border-color: var(--danger);
  color: #ffffff;
}
.btn.danger-fill:hover {
  filter: brightness(1.08);
}
.btn.sm {
  padding: 5px 12px;
  font-size: 13px;
}
.btn.xs {
  padding: 3px 10px;
  font-size: 12px;
}

/* ============ 空态 ============ */
.empty {
  color: var(--text-2);
  font-size: 13px;
  text-align: center;
  padding: 30px 10px;
}

/* ============ 弹窗 ============ */
.modal-mask {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.45);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 50;
}
.modal {
  width: 460px;
  max-width: calc(100vw - 40px);
  max-height: calc(100vh - 40px);
  background: var(--card);
  border: 1px solid var(--border);
  border-radius: 10px;
  padding: 22px;
  display: flex;
  flex-direction: column;
  gap: 16px;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.25);
  overflow-y: auto;
}
.modal h3 {
  font-size: 16px;
}
.modal-actions {
  display: flex;
  justify-content: flex-end;
  gap: 10px;
}
.close-modal {
  width: 420px;
}
.confirm-modal {
  width: 380px;
  text-align: center;
  gap: 10px;
}
.confirm-icon {
  width: 46px;
  height: 46px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  background: rgba(196, 43, 28, 0.12);
  color: var(--danger);
  margin: 2px auto 4px;
}
.confirm-target {
  font-weight: 600;
  font-size: 14px;
  max-width: 100%;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.confirm-actions {
  width: 100%;
  justify-content: center;
  margin-top: 6px;
}
.confirm-actions .btn {
  min-width: 104px;
}
.confirm-modal .modal-text,
.confirm-modal .modal-hint {
  margin-top: 0;
}
.modal-text {
  font-size: 13px;
  color: var(--text-2);
  line-height: 1.6;
  margin-top: -4px;
}
.modal-hint {
  font-size: 11px;
  color: var(--text-2);
  margin-top: -8px;
}
.check-row {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 13px;
  cursor: pointer;
  user-select: none;
}
.check-row input {
  width: 15px;
  height: 15px;
  accent-color: var(--accent);
  cursor: pointer;
}

/* ============ Toast ============ */
.toast {
  position: fixed;
  bottom: 24px;
  left: 50%;
  transform: translateX(-50%);
  background: var(--text);
  color: var(--bg);
  padding: 8px 18px;
  border-radius: 6px;
  font-size: 13px;
  z-index: 60;
  box-shadow: 0 4px 16px rgba(0, 0, 0, 0.3);
}
.toast-enter-active,
.toast-leave-active {
  transition:
    opacity 0.2s,
    transform 0.2s;
}
.toast-enter-from,
.toast-leave-to {
  opacity: 0;
  transform: translateX(-50%) translateY(8px);
}

/* 滚动条 */
::-webkit-scrollbar {
  width: 8px;
}
::-webkit-scrollbar-thumb {
  background: var(--border-strong);
  border-radius: 4px;
}
/* ============ WinUI 3 微交互与聚焦 ============ */

/* 控件统一圆角（WinUI 3 控件 4px） */
.lang-btn,
.icon-btn,
.input,
.kbd-btn,
.btn,
.seg,
.hdr-badge {
  border-radius: var(--radius-control);
}

/* 键盘可达性：焦点环 */
.btn:focus-visible,
.lang-btn:focus-visible,
.icon-btn:focus-visible,
.input:focus-visible,
.kbd-btn:focus-visible,
.seg-item:focus-visible {
  outline: 2px solid var(--accent);
  outline-offset: 2px;
}
.switch input:focus-visible + .track {
  outline: 2px solid var(--accent);
  outline-offset: 2px;
}

/* 按下（Pressed）微反馈 */
.btn,
.lang-btn,
.icon-btn,
.kbd-btn,
.seg-item {
  transition:
    background var(--dur-fast) var(--ease),
    border-color var(--dur-fast) var(--ease),
    color var(--dur-fast) var(--ease),
    transform var(--dur-fast) var(--ease),
    filter var(--dur-fast) var(--ease);
}
.btn:active,
.lang-btn:active,
.icon-btn:active,
.kbd-btn:active,
.seg-item:active {
  transform: translateY(1px) scale(0.98);
}
.btn.primary:hover {
  filter: brightness(1.07) saturate(1.08);
}
.btn.primary:active {
  filter: brightness(0.92);
}
.btn.danger-fill:hover {
  filter: brightness(1.08);
}
.btn.danger-fill:active {
  filter: brightness(0.88);
}

/* 卡片悬停提升 + 选中强调 */
.plan-card {
  transition:
    border-color var(--dur) var(--ease),
    background var(--dur) var(--ease),
    box-shadow var(--dur) var(--ease),
    transform var(--dur) var(--ease);
}
.plan-card:hover {
  box-shadow:
    0 2px 4px rgba(0, 0, 0, 0.08),
    0 8px 24px rgba(0, 0, 0, 0.1);
  transform: translateY(-1px);
}
.plan-card.active {
  background: var(--accent-subtle);
}

/* 开关：WinUI 风格拇指按下变宽 + 平滑过渡 */
.switch .track {
  transition:
    background var(--dur) var(--ease),
    border-color var(--dur) var(--ease);
}
.switch .thumb {
  transition:
    all var(--dur) var(--ease);
}
.switch:active .thumb {
  width: 14px;
}

/* 输入框悬停 */
.input:hover:not(:focus) {
  border-color: var(--text-3);
}

/* 弹窗：Acrylic 遮罩 + 对话框阴影 */
.modal-mask {
  background: rgba(0, 0, 0, 0.32);
  backdrop-filter: blur(6px);
}
.modal {
  border-radius: var(--radius-surface);
  border: 1px solid var(--border-strong);
  box-shadow: var(--shadow-dialog);
}

/* Toast 圆角 */
.toast {
  border-radius: var(--radius-surface);
}

/* 滚动条 */
::-webkit-scrollbar-thumb:hover {
  background: var(--text-3);
}

/* 拖拽幽灵：跟随鼠标的方案缩略框 */
.drag-ghost {
  position: fixed;
  pointer-events: none;
  z-index: 1000;
  transform: translate(-50%, -50%);
  padding: 8px 14px;
  max-width: 260px;
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
  font-size: 13px;
  font-weight: 600;
  color: var(--text);
  background: var(--card);
  border: 1px solid var(--accent);
  border-radius: var(--radius-surface);
  box-shadow: var(--shadow-dialog);
}
</style>
