import os
import sys
import shutil
import subprocess
import ctypes
from ctypes import wintypes
import threading
import urllib.request
import json
import re
import math
import time
import customtkinter as ctk

# ─── Палитры ───
THEME_LIGHT = {
    "bg": "#d64b7a", "panel": "#c83e64", "panel_dark": "#b8325a", "border": "#b8325a",
    "text": "#ffffff", "muted": "#f8d5e3", "btn_bg": "#ffffff", "btn_hover": "#ffe4e9",
    "btn_text": "#5c2a3b", "danger_bg": "#5c2a3b", "danger_hover": "#3d1b27",
    "hover_dark": "#7a2a44", "hover_dark_soft": "#a83254",
    "success": "#ffffff", "error": "#000000",
    "input_bg": "#fce4ec", "input_text": "#5c2a3b",
    "flash_green": "#7bed9f", "flash_red": "#ff6b81",
    "tab_active_bg": "#ffffff", "tab_active_text": "#5c2a3b",
    "tab_inactive_bg": "#c83e64", "tab_inactive_text": "#f8d5e3",
    "tab_hover_bg": "#ffe4e9",
}

THEME_DARK = {
    "bg": "#0f172a", "panel": "#1e293b", "panel_dark": "#0b1220", "border": "#334155",
    "text": "#e2e8f0", "muted": "#94a3b8", "btn_bg": "#1e293b", "btn_hover": "#334155",
    "btn_text": "#e2e8f0", "danger_bg": "#7f1d1d", "danger_hover": "#991b1b",
    "hover_dark": "#475569", "hover_dark_soft": "#64748b",
    "success": "#22c55e", "error": "#ef4444",
    "input_bg": "#1e293b", "input_text": "#e2e8f0",
    "flash_green": "#22c55e", "flash_red": "#ef4444",
    "tab_active_bg": "#334155", "tab_active_text": "#e2e8f0",
    "tab_inactive_bg": "#1e293b", "tab_inactive_text": "#94a3b8",
    "tab_hover_bg": "#475569",
}

COLORS = dict(THEME_LIGHT)

# ─── Easing ───
def ease_out_cubic(t):
    return 1 - (1 - t) ** 3

def ease_in_out_cubic(t):
    return 4 * t * t * t if t < 0.5 else 1 - ((-2 * t + 2) ** 3) / 2

def ease_out_quart(t):
    return 1 - (1 - t) ** 4

def lerp_color(c1, c2, t):
    t = max(0.0, min(1.0, t))
    r1, g1, b1 = int(c1[1:3], 16), int(c1[3:5], 16), int(c1[5:7], 16)
    r2, g2, b2 = int(c2[1:3], 16), int(c2[3:5], 16), int(c2[5:7], 16)
    return f"#{int(r1 + (r2 - r1) * t):02x}{int(g1 + (g2 - g1) * t):02x}{int(b1 + (b2 - b1) * t):02x}"

def is_admin():
    try:
        return ctypes.windll.shell32.IsUserAnAdmin()
    except Exception:
        return False

def _theme_config_path():
    base = os.environ.get("LOCALAPPDATA") or os.path.expanduser("~")
    return os.path.join(base, "FortniteOptimizer", "theme.txt")

def load_saved_theme():
    try:
        p = _theme_config_path()
        if os.path.exists(p):
            with open(p, "r", encoding="utf-8") as f:
                val = f.read().strip()
                if val in ("light", "dark"):
                    return val
    except Exception:
        pass
    return "light"

def save_theme(mode):
    try:
        p = _theme_config_path()
        os.makedirs(os.path.dirname(p), exist_ok=True)
        with open(p, "w", encoding="utf-8") as f:
            f.write(mode)
    except Exception:
        pass

# ─── Конфиг вкладки «Игра» ───
def _game_config_path():
    base = os.environ.get("LOCALAPPDATA") or os.path.expanduser("~")
    return os.path.join(base, "FortniteOptimizer", "game_config.json")

def load_game_config():
    try:
        p = _game_config_path()
        if os.path.exists(p):
            with open(p, "r", encoding="utf-8") as f:
                return json.load(f)
    except Exception:
        pass
    return {}

def save_game_config(cfg: dict):
    try:
        p = _game_config_path()
        os.makedirs(os.path.dirname(p), exist_ok=True)
        with open(p, "w", encoding="utf-8") as f:
            json.dump(cfg, f, ensure_ascii=False, indent=2)
    except Exception:
        pass

# ─── Низкоуровневые утилиты ───

def _enable_privilege(privilege_name):
    try:
        advapi32 = ctypes.windll.advapi32
        kernel32 = ctypes.windll.kernel32
        token = wintypes.HANDLE()
        TOKEN_ADJUST_PRIVILEGES = 0x20
        TOKEN_QUERY = 0x8
        if not advapi32.OpenProcessToken(kernel32.GetCurrentProcess(),
                                         TOKEN_ADJUST_PRIVILEGES | TOKEN_QUERY,
                                         ctypes.byref(token)):
            return False

        class LUID(ctypes.Structure):
            _fields_ = [("LowPart", wintypes.DWORD), ("HighPart", wintypes.LONG)]

        class LUID_AND_ATTRIBUTES(ctypes.Structure):
            _fields_ = [("Luid", LUID), ("Attributes", wintypes.DWORD)]

        class TOKEN_PRIVILEGES(ctypes.Structure):
            _fields_ = [("PrivilegeCount", wintypes.DWORD),
                        ("Privileges", LUID_AND_ATTRIBUTES * 1)]

        luid = LUID()
        if not advapi32.LookupPrivilegeValueW(None, privilege_name, ctypes.byref(luid)):
            return False

        tp = TOKEN_PRIVILEGES()
        tp.PrivilegeCount = 1
        tp.Privileges[0].Luid = luid
        tp.Privileges[0].Attributes = 0x2

        advapi32.AdjustTokenPrivileges(token, False, ctypes.byref(tp), 0, None, None)
        return True
    except Exception:
        return False

def clear_standby_list():
    _enable_privilege("SeProfileSingleProcessPrivilege")
    ntdll = ctypes.windll.ntdll
    ntdll.NtSetSystemInformation.argtypes = [ctypes.c_int, ctypes.c_void_p, ctypes.c_ulong]
    ntdll.NtSetSystemInformation.restype = ctypes.c_uint32
    command = ctypes.c_ulong(4)
    status = ntdll.NtSetSystemInformation(80, ctypes.byref(command), ctypes.sizeof(command))
    return status == 0

def set_timer_resolution(ms=0.5):
    try:
        ntdll = ctypes.windll.ntdll
        target = int(ms * 10000)
        actual = ctypes.c_ulong()
        status = ntdll.NtSetTimerResolution(target, 1, ctypes.byref(actual))
        if status == 0:
            return actual.value / 10000.0
        return None
    except Exception:
        return None

def reset_timer_resolution():
    try:
        ntdll = ctypes.windll.ntdll
        actual = ctypes.c_ulong()
        ntdll.NtSetTimerResolution(0, 0, ctypes.byref(actual))
        return True
    except Exception:
        return False

def suspend_process(pid):
    try:
        ntdll = ctypes.windll.ntdll
        kernel32 = ctypes.windll.kernel32
        PROCESS_SUSPEND_RESUME = 0x0800
        handle = kernel32.OpenProcess(PROCESS_SUSPEND_RESUME, False, pid)
        if handle:
            ntdll.NtSuspendProcess(handle)
            kernel32.CloseHandle(handle)
            return True
        return False
    except Exception:
        return False

def resume_process(pid):
    try:
        ntdll = ctypes.windll.ntdll
        kernel32 = ctypes.windll.kernel32
        PROCESS_SUSPEND_RESUME = 0x0800
        handle = kernel32.OpenProcess(PROCESS_SUSPEND_RESUME, False, pid)
        if handle:
            ntdll.NtResumeProcess(handle)
            kernel32.CloseHandle(handle)
            return True
        return False
    except Exception:
        return False

def get_pid_by_name(name):
    pids = []
    try:
        out = subprocess.run(["tasklist", "/FI", f"IMAGENAME eq {name}", "/FO", "CSV", "/NH"],
                             capture_output=True, text=True, creationflags=subprocess.CREATE_NO_WINDOW)
        for line in out.stdout.splitlines():
            parts = line.strip().strip('"').split('","')
            if len(parts) >= 2:
                try:
                    pids.append(int(parts[1]))
                except ValueError:
                    pass
    except Exception:
        pass
    return pids


class FortniteOptimizerApp:
    ANIM_FRAME_MS = 16
    SUSPENDED_PIDS = []

    def __init__(self):
        self.theme_mode = load_saved_theme()
        COLORS.clear()
        COLORS.update(THEME_LIGHT if self.theme_mode == "light" else THEME_DARK)

        ctk.set_appearance_mode("dark" if self.theme_mode == "dark" else "light")
        ctk.set_default_color_theme("blue")

        self.root = ctk.CTk()
        self.root.title("Fortnite Windows Optimizer")
        self.root.geometry("1600x900")
        self.root.resizable(True, True)
        self.root.minsize(1200, 700)
        self.root.configure(fg_color=COLORS["bg"])

        try:
            self.root.attributes("-alpha", 0.0)
            self._fade_in_window()
        except Exception:
            pass

        self.admin_status = is_admin()
        self.is_launching = False
        self.countdown_job = None
        self.seconds_left = 60
        self._anim_jobs = {}
        self._log_counter = 0
        self._active_tab = "main"
        self._pulse_start_ts = time.time()
        self._pulse_started = False
        self._batch_running = False
        self._timer_active = False
        self.game_config = load_game_config()

        self._build_ui()

        if not self.admin_status:
            self.root.after(400, self._show_admin_warning)

        self.root.after(600, self._start_pulses)

    def _start_pulses(self):
        if self._pulse_started:
            return
        self._pulse_started = True
        self._pulse_tick()

    # ─────────────────────────────────────────────────────────────
    # Смена темы
    # ─────────────────────────────────────────────────────────────
    def toggle_theme(self):
        old_bg = COLORS["bg"]
        self.theme_mode = "dark" if self.theme_mode == "light" else "light"
        save_theme(self.theme_mode)
        new_palette = THEME_DARK if self.theme_mode == "dark" else THEME_LIGHT
        COLORS.clear()
        COLORS.update(new_palette)
        try:
            ctk.set_appearance_mode("dark" if self.theme_mode == "dark" else "light")
        except Exception:
            pass
        self._fade_color(self.root, "fg_color", old_bg, COLORS["bg"],
                         duration=320, easing=ease_in_out_cubic)
        self.root.after(80, self._rebuild_ui_for_theme)

    def _rebuild_ui_for_theme(self):
        saved_dns_primary = ""
        saved_dns_alt = ""
        saved_res_w = str(self.game_config.get("resolution_w", 1920))
        saved_res_h = str(self.game_config.get("resolution_h", 1080))
        saved_region = self.game_config.get("region", "Europe")
        try:
            saved_dns_primary = self.dns_primary.get()
            saved_dns_alt = self.dns_alt.get()
            saved_res_w = self.res_w.get()
            saved_res_h = self.res_h.get()
            saved_region = self.region_var.get()
        except Exception:
            pass
        for job in list(self._anim_jobs.values()):
            try:
                self.root.after_cancel(job)
            except Exception:
                pass
        self._anim_jobs.clear()
        for w in list(self.root.winfo_children()):
            try:
                w.destroy()
            except Exception:
                pass
        self._build_ui()
        try:
            self.dns_primary.insert(0, saved_dns_primary)
            self.dns_alt.insert(0, saved_dns_alt)
            self.res_w.delete(0, "end"); self.res_w.insert(0, saved_res_w)
            self.res_h.delete(0, "end"); self.res_h.insert(0, saved_res_h)
            self.region_var.set(saved_region)
        except Exception:
            pass
        if self._active_tab != "main":
            self._switch_tab(self._active_tab, animate=False)
        try:
            self.root.update_idletasks()
        except Exception:
            pass
        self.root.after(30, lambda: self._force_repaint_canvas(self.root))

    def _force_repaint_canvas(self, widget):
        try:
            for child in widget.winfo_children():
                if child.winfo_class() == "Canvas":
                    try:
                        child.configure(bg=COLORS["bg"], highlightthickness=0, bd=0)
                    except Exception:
                        pass
                self._force_repaint_canvas(child)
        except Exception:
            pass

    def _fade_in_window(self, i=0, frames=18):
        if i > frames:
            try:
                self.root.attributes("-alpha", 1.0)
            except Exception:
                pass
            return
        try:
            t = ease_out_quart(i / frames)
            self.root.attributes("-alpha", max(0.0, min(1.0, t)))
        except Exception:
            return
        self.root.after(24, lambda: self._fade_in_window(i + 1, frames))

    def _fade_out_window(self, on_done=None, i=0, frames=14):
        if i > frames:
            if on_done:
                on_done()
            return
        try:
            t = ease_in_out_cubic(i / frames)
            self.root.attributes("-alpha", max(0.0, 1.0 - t))
        except Exception:
            if on_done:
                on_done()
            return
        self.root.after(20, lambda: self._fade_out_window(on_done, i + 1, frames))

    def _fade_color(self, widget, attr, from_hex, to_hex, duration=160,
                    on_done=None, key=None, easing=None):
        easing = easing or ease_in_out_cubic
        if key:
            prev = self._anim_jobs.get(key)
            if prev:
                try:
                    self.root.after_cancel(prev)
                except Exception:
                    pass
                self._anim_jobs.pop(key, None)
        start = time.time()
        duration = max(40, duration) / 1000.0

        def step():
            try:
                if not widget.winfo_exists():
                    if key:
                        self._anim_jobs.pop(key, None)
                    return
            except Exception:
                return
            elapsed = time.time() - start
            t = min(1.0, elapsed / duration)
            et = easing(t)
            col = lerp_color(from_hex, to_hex, et)
            try:
                widget.configure(**{attr: col})
            except Exception:
                if key:
                    self._anim_jobs.pop(key, None)
                return
            if t >= 1.0:
                if on_done:
                    try:
                        on_done()
                    except Exception:
                        pass
                if key:
                    self._anim_jobs.pop(key, None)
                return
            job = self.root.after(self.ANIM_FRAME_MS, step)
            if key:
                self._anim_jobs[key] = job
        step()

    def _pulse_tick(self):
        t = time.time() - self._pulse_start_ts
        try:
            if hasattr(self, "status") and self.status.winfo_exists():
                k = (math.sin(t * 1.8) + 1) / 2
                k = ease_in_out_cubic(k)
                self.status.configure(
                    text_color=lerp_color(COLORS["muted"], COLORS["success"], k))
        except Exception:
            pass
        try:
            if hasattr(self, "title_icon_label") and self.title_icon_label.winfo_exists():
                k = (math.sin(t * 1.4) + 1) / 2
                k = ease_in_out_cubic(k)
                self.title_icon_label.configure(
                    text_color=lerp_color(COLORS["muted"], COLORS["text"], k))
        except Exception:
            pass
        try:
            if (hasattr(self, "epic_btn") and self.epic_btn.winfo_exists()
                    and not self.is_launching and self.epic_btn.winfo_ismapped()):
                k = (math.sin(t * 1.4) + 1) / 2
                k = ease_in_out_cubic(k)
                self.epic_btn.configure(
                    text_color=lerp_color(COLORS["btn_text"], COLORS["success"], k * 0.5))
        except Exception:
            pass
        self.root.after(40, self._pulse_tick)

    # ─────────────────────────────────────────────────────────────
    # Вкладки (без анимации появления)
    # ─────────────────────────────────────────────────────────────
    def _build_tabs(self, parent):
        self.tab_bar = ctk.CTkFrame(parent, fg_color="transparent")
        self.tab_bar.pack(fill="x", padx=0, pady=(0, 8))
        self.tab_buttons = {}
        self.tab_frames = {}
        tabs = [
            ("main", "Главная"),
            ("pre", "Перед игрой"),
            ("game", "Игра"),
            ("net", "Сеть"),
        ]
        for key, label in tabs:
            btn = ctk.CTkButton(
                self.tab_bar, text=label,
                font=ctk.CTkFont("Segoe UI", 10, "bold"),
                fg_color=COLORS["tab_inactive_bg"],
                text_color=COLORS["tab_inactive_text"],
                hover_color=COLORS["tab_hover_bg"],
                height=34, width=130, corner_radius=6,
                command=lambda k=key: self._switch_tab(k)
            )
            btn.pack(side="left", padx=(0, 6))
            self.tab_buttons[key] = btn
        self.tab_content = ctk.CTkFrame(parent, fg_color="transparent")
        self.tab_content.pack(fill="both", expand=True)
        self.tab_content.grid_rowconfigure(0, weight=1)
        self.tab_content.grid_columnconfigure(0, weight=1)
        for key, _ in tabs:
            f = ctk.CTkFrame(self.tab_content, fg_color="transparent")
            f.grid(row=0, column=0, sticky="nsew")
            self.tab_frames[key] = f
        self._build_main_tab(self.tab_frames["main"])
        self._build_pre_game_tab(self.tab_frames["pre"])
        self._build_game_tab(self.tab_frames["game"])
        self._build_net_tab(self.tab_frames["net"])
        self._switch_tab(self._active_tab, animate=False)

    def _switch_tab(self, key, animate=True):
        if key not in self.tab_frames:
            return
        for k, f in self.tab_frames.items():
            try:
                f.grid_remove()
            except Exception:
                pass
        self._active_tab = key
        for k, btn in self.tab_buttons.items():
            if k == key:
                btn.configure(
                    fg_color=COLORS["tab_active_bg"],
                    text_color=COLORS["tab_active_text"],
                    hover_color=COLORS["tab_active_bg"],
                )
            else:
                btn.configure(
                    fg_color=COLORS["tab_inactive_bg"],
                    text_color=COLORS["tab_inactive_text"],
                    hover_color=COLORS["tab_hover_bg"],
                )
        target = self.tab_frames[key]
        target.grid()
        try:
            self.tab_content.update_idletasks()
        except Exception:
            pass
        self._force_repaint_canvas(self.tab_content)

    # ─────────────────────────────────────────────────────────────
    # UI
    # ─────────────────────────────────────────────────────────────
    def _build_ui(self):
        header = ctk.CTkFrame(self.root, fg_color="transparent")
        header.pack(fill="x", padx=22, pady=(16, 6))
        title_frame = ctk.CTkFrame(header, fg_color="transparent")
        title_frame.pack(side="left")
        title_row = ctk.CTkFrame(title_frame, fg_color="transparent")
        title_row.pack(anchor="w")
        self.title_icon_label = ctk.CTkLabel(title_row, text="⚡",
                                             font=ctk.CTkFont("Segoe UI", 18, "bold"),
                                             text_color=COLORS["text"])
        self.title_icon_label.pack(side="left")
        ctk.CTkLabel(title_row, text=" NYASHKA OPTIMIZER",
                     font=ctk.CTkFont("Segoe UI", 18, "bold"),
                     text_color=COLORS["text"]).pack(side="left")
        ctk.CTkLabel(title_frame, text="Windows · Fortnite Performance Suite",
                     font=ctk.CTkFont("Segoe UI", 9),
                     text_color=COLORS["muted"]).pack(anchor="w")
        right_header = ctk.CTkFrame(header, fg_color="transparent")
        right_header.pack(side="right")
        theme_btn_row = ctk.CTkFrame(right_header, fg_color="transparent")
        theme_btn_row.pack(anchor="e", pady=(0, 6))
        theme_icon = "☀️" if self.theme_mode == "dark" else "🌙"
        theme_label = "Светлая" if self.theme_mode == "dark" else "Тёмная"
        self.theme_btn = ctk.CTkButton(
            theme_btn_row, text=f"{theme_icon}  {theme_label}",
            font=ctk.CTkFont("Segoe UI", 9, "bold"),
            fg_color=COLORS["btn_bg"], text_color=COLORS["btn_text"],
            hover_color=COLORS["btn_hover"],
            height=28, width=118, corner_radius=6,
            command=self.toggle_theme
        )
        self.theme_btn.pack(side="right")
        admin_frame = ctk.CTkFrame(right_header, fg_color="transparent")
        admin_frame.pack(anchor="e")
        if self.admin_status:
            status_text, status_color = "●  Права Администратора", COLORS["success"]
        else:
            status_text, status_color = "●  Без прав Админа", COLORS["muted"]
        ctk.CTkLabel(admin_frame, text=status_text,
                     font=ctk.CTkFont("Segoe UI", 8, "bold"),
                     text_color=status_color).pack(anchor="e", pady=(2, 4))
        if not self.admin_status:
            self.restart_btn = ctk.CTkButton(
                admin_frame, text="Перезапустить от Админа",
                font=ctk.CTkFont("Segoe UI", 8),
                fg_color=COLORS["btn_bg"], text_color=COLORS["btn_text"],
                hover_color=COLORS["btn_hover"],
                height=26, width=190, corner_radius=6,
                command=lambda: self.restart_as_admin()
            )
            self.restart_btn.pack(anchor="e")
        tabs_wrapper = ctk.CTkFrame(self.root, fg_color="transparent")
        tabs_wrapper.pack(fill="both", expand=True, padx=22, pady=(10, 6))
        self._build_tabs(tabs_wrapper)
        ctk.CTkLabel(self.root, text="СИСТЕМНЫЙ ЖУРНАЛ",
                     font=ctk.CTkFont("Segoe UI", 8, "bold"),
                     text_color=COLORS["muted"]).pack(anchor="w", padx=22)
        self.log_box = ctk.CTkTextbox(
            self.root, height=90,
            fg_color=COLORS["panel"], text_color=COLORS["text"],
            font=ctk.CTkFont("Consolas", 8),
            corner_radius=6, border_width=0
        )
        self.log_box.pack(fill="x", padx=22, pady=(4, 8))
        self.log_box.configure(state="disabled")
        self.status = ctk.CTkLabel(
            self.root, text="●  Готов к работе",
            font=ctk.CTkFont("Segoe UI", 8),
            text_color=COLORS["success"], anchor="w"
        )
        self.status.pack(fill="x", padx=22, pady=(0, 12))
        self.log("Программа готова. Закройте Fortnite перед сменой настроек.")
        if self.game_config:
            self.log(f"Загружен сохранённый конфиг: {self.game_config.get('resolution_w', '?')}×"
                     f"{self.game_config.get('resolution_h', '?')}, регион {self.game_config.get('region', '?')}.")

    def _build_main_tab(self, parent):
        self.epic_btn = ctk.CTkButton(
            parent, text="▶   ЗАПУСТИТЬ FORTNITE",
            font=ctk.CTkFont("Segoe UI", 13, "bold"),
            fg_color=COLORS["btn_bg"], text_color=COLORS["btn_text"],
            hover_color=COLORS["btn_hover"],
            height=50, corner_radius=8,
            command=self._on_launch_click
        )
        self.epic_btn.pack(fill="x", pady=(14, 10))

        self._make_button(parent, "🔥   ПРИМЕНИТЬ ВСЕ ОПТИМАЛЬНЫЕ НАСТРОЙКИ",
                          self.apply_all_optimizations, danger=False)

        self.cancel_btn = ctk.CTkButton(
            parent, text="⏹   ОТМЕНИТЬ ЗАПУСК (60с)",
            font=ctk.CTkFont("Segoe UI", 13, "bold"),
            fg_color=COLORS["danger_bg"], text_color=COLORS["text"],
            hover_color=COLORS["danger_hover"],
            height=50, corner_radius=8,
            command=self.cancel_launch
        )

    def _build_pre_game_tab(self, parent):
        scroll = ctk.CTkScrollableFrame(parent,
                                        fg_color=COLORS["bg"],
                                        bg_color=COLORS["bg"],
                                        scrollbar_button_color=COLORS["panel"],
                                        scrollbar_button_hover_color=COLORS["hover_dark_soft"])
        scroll.pack(fill="both", expand=True, padx=2, pady=2)

        ctk.CTkLabel(scroll, text="ОПТИМИЗАЦИЯ WINDOWS",
                     font=ctk.CTkFont("Segoe UI", 8, "bold"),
                     text_color=COLORS["muted"]).pack(anchor="w", pady=(14, 6))

        self._make_button(scroll, "🧹   Очистить кэш Windows и Fortnite", self.clear_cache)
        self._make_button(scroll, "🚀   Включить максимальную производительность", self.set_high_performance)
        self._make_button(scroll, "🌐   Очистить кэш DNS (для пинга)", self.flush_dns)
        self._make_button(scroll, "🎮   Отключить Game DVR (Xbox Game Bar)", self.disable_game_dvr)
        self._make_button(scroll, "💾   Очистить Standby List (кэш RAM)", self.clear_standby_memory)
        self._make_button(scroll, "⚙️   Отключить ненужные службы", self.disable_services)
        self._make_button(scroll, "📋   Очистить буфер обмена", self.clear_clipboard)
        self._make_button(scroll, "🌐   Сбросить сетевые протоколы (Winsock)", self.reset_winsock)
        self._make_button(scroll, "❌   Закрыть фоновые программы", self.kill_processes, danger=True)
        self._make_button(scroll, "🧊   Заморозить фоновые процессы (Suspend)", self.suspend_background_processes)
        self._make_button(scroll, "🔥   Разморозить процессы (Resume)", self.resume_background_processes)

        ctk.CTkLabel(scroll, text="РАСШИРЕННАЯ ОПТИМИЗАЦИЯ",
                     font=ctk.CTkFont("Segoe UI", 8, "bold"),
                     text_color=COLORS["muted"]).pack(anchor="w", pady=(14, 6))

        self._make_button(scroll, "🎯   Отключить Core Parking (все ядра)", self.disable_core_parking)
        self._make_button(scroll, "⚡   Агрессивный режим CPU (PERFEPP 0)", self.set_aggressive_cpu)
        self._make_button(scroll, "🖥️   Отключить визуальные эффекты Windows", self.disable_visual_effects)
        self._make_button(scroll, "📡   Оптимизировать TCP (снижение лагов)", self.optimize_tcp)
        self._make_button(scroll, "🗑️   Очистить Prefetch (старые файлы)", self.clear_prefetch)
        self._make_button(scroll, "🔄   Полный сброс сети (Winsock + IP)", self.full_network_reset, danger=True)

        ctk.CTkLabel(scroll, text="ТАЙМИНГИ И HPET",
                     font=ctk.CTkFont("Segoe UI", 8, "bold"),
                     text_color=COLORS["muted"]).pack(anchor="w", pady=(14, 6))
        self._make_button(scroll, "⏱️   Понизить Timer Resolution (0.5 мс)", self.set_timer_res)
        self._make_button(scroll, "⏱️   Сбросить Timer Resolution", self.reset_timer_res)
        self._make_button(scroll, "🕒   Проверить HPET (High Precision Event Timer)", self.check_hpet)
        self._make_button(scroll, "🕒   Отключить HPET (useplatformclock=false)", self.disable_hpet, danger=True)

        ctk.CTkLabel(scroll, text="ЗАДЕРЖКА ВВОДА (КЛАВИАТУРА / МЫШЬ)",
                     font=ctk.CTkFont("Segoe UI", 8, "bold"),
                     text_color=COLORS["muted"]).pack(anchor="w", pady=(14, 6))
        self._make_button(scroll, "⌨️   Убрать задержку клавиатуры (Filter Keys OFF)", self.disable_keyboard_delay)
        self._make_button(scroll, "⌨️   Восстановить стандартную клавиатуру", self.restore_keyboard_delay)
        self._make_button(scroll, "🖱️   Отключить акселерацию мыши", self.disable_mouse_acceleration)

        ctk.CTkLabel(scroll, text="БЕЗОПАСНОСТЬ",
                     font=ctk.CTkFont("Segoe UI", 8, "bold"),
                     text_color=COLORS["muted"]).pack(anchor="w", pady=(14, 6))
        self._make_button(scroll, "💾   Создать точку восстановления", self.create_restore_point)

    def _build_game_tab(self, parent):
        scroll = ctk.CTkScrollableFrame(parent,
                                        fg_color=COLORS["bg"],
                                        bg_color=COLORS["bg"],
                                        scrollbar_button_color=COLORS["panel"],
                                        scrollbar_button_hover_color=COLORS["hover_dark_soft"])
        scroll.pack(fill="both", expand=True, padx=2, pady=2)

        ctk.CTkLabel(scroll, text="РАЗРЕШЕНИЕ ЭКРАНА",
                     font=ctk.CTkFont("Segoe UI", 8, "bold"),
                     text_color=COLORS["muted"]).pack(anchor="w", pady=(6, 6))

        presets_frame = ctk.CTkFrame(scroll, fg_color="transparent")
        presets_frame.pack(fill="x", pady=(0, 6))

        ratios = {
            "4:3": [("1440×1080", 1440, 1080), ("1280×960", 1280, 960), ("1024×768", 1024, 768)],
            "16:9": [("1920×1080", 1920, 1080), ("1600×900", 1600, 900), ("1280×720", 1280, 720)],
            "5:4": [("1280×1024", 1280, 1024), ("1350×1080", 1350, 1080), ("1152×864", 1152, 864)],
            "16:10": [("1728×1080", 1728, 1080), ("1680×1050", 1680, 1050), ("1440×900", 1440, 900)],
        }
        for i, (ratio, items) in enumerate(ratios.items()):
            col = ctk.CTkFrame(presets_frame, fg_color="transparent")
            col.pack(side="left", fill="x", expand=True, padx=(0 if i == 0 else 6, 0))
            ctk.CTkLabel(col, text=ratio, font=ctk.CTkFont("Segoe UI", 7),
                         text_color=COLORS["muted"]).pack(anchor="w", pady=(0, 2))
            for label, w, h in items:
                ctk.CTkButton(col, text=label, font=ctk.CTkFont("Consolas", 8),
                              fg_color=COLORS["panel"], text_color=COLORS["text"],
                              hover_color=COLORS["hover_dark_soft"],
                              height=24, corner_radius=4,
                              command=lambda ww=w, hh=h: self.apply_resolution(ww, hh)).pack(fill="x", pady=2)

        custom_frame = ctk.CTkFrame(scroll, fg_color="transparent")
        custom_frame.pack(fill="x", pady=(8, 10))
        ctk.CTkLabel(custom_frame, text="Своё:", font=ctk.CTkFont("Segoe UI", 8),
                     text_color=COLORS["muted"]).pack(side="left", padx=(0, 6))

        self.res_w = ctk.CTkEntry(custom_frame, width=66, height=28,
                                  font=ctk.CTkFont("Consolas", 9), justify="center",
                                  fg_color=COLORS["input_bg"], text_color=COLORS["input_text"], corner_radius=4)
        self.res_w.pack(side="left", padx=2)
        saved_w = str(self.game_config.get("resolution_w", 1920))
        self.res_w.insert(0, saved_w)

        ctk.CTkLabel(custom_frame, text="×", font=ctk.CTkFont("Segoe UI", 9),
                     text_color=COLORS["muted"]).pack(side="left", padx=2)

        self.res_h = ctk.CTkEntry(custom_frame, width=66, height=28,
                                  font=ctk.CTkFont("Consolas", 9), justify="center",
                                  fg_color=COLORS["input_bg"], text_color=COLORS["input_text"], corner_radius=4)
        self.res_h.pack(side="left", padx=2)
        saved_h = str(self.game_config.get("resolution_h", 1080))
        self.res_h.insert(0, saved_h)

        self._make_small_btn(custom_frame, "Применить",
                             lambda: self.apply_resolution(self.res_w.get(), self.res_h.get())).pack(side="left",
                                                                                                     padx=8)

        ctk.CTkLabel(scroll, text="РЕГИОН ПОДБОРА (МАТЧМЕЙКИНГ)",
                     font=ctk.CTkFont("Segoe UI", 8, "bold"),
                     text_color=COLORS["muted"]).pack(anchor="w", pady=(10, 6))

        region_frame = ctk.CTkFrame(scroll, fg_color="transparent")
        region_frame.pack(fill="x", pady=(0, 8))

        regions = ["Europe", "NA-East", "NA-Central", "NA-West", "Asia", "Oceania", "Brazil", "Middle East"]
        saved_region = self.game_config.get("region", "Europe")
        if saved_region not in regions:
            saved_region = "Europe"
        self.region_var = ctk.StringVar(value=saved_region)
        self.region_menu = ctk.CTkOptionMenu(
            region_frame, values=regions, variable=self.region_var,
            width=150, height=28, font=ctk.CTkFont("Segoe UI", 8),
            fg_color=COLORS["input_bg"], text_color=COLORS["input_text"],
            button_color=COLORS["panel"], button_hover_color=COLORS["hover_dark_soft"],
            dropdown_fg_color=COLORS["panel"], dropdown_text_color=COLORS["text"],
            dropdown_hover_color=COLORS["hover_dark_soft"]
        )
        self.region_menu.pack(side="left")
        self._make_small_btn(region_frame, "Применить регион", self.apply_region).pack(side="left", padx=8)

        ctk.CTkLabel(scroll, text="⚠️ Регион лучше менять в самой игре (Настройки → Игра).",
                     font=ctk.CTkFont("Segoe UI", 7),
                     text_color=COLORS["muted"]).pack(anchor="w")

        ctk.CTkLabel(scroll, text="ИГРОВЫЕ ОПТИМИЗАЦИИ",
                     font=ctk.CTkFont("Segoe UI", 8, "bold"),
                     text_color=COLORS["muted"]).pack(anchor="w", pady=(14, 6))

        self._make_button(scroll, "🎮   Включить Game Mode (принудительно)", self.enable_game_mode)
        self._make_button(scroll, "🖥️   Отключить Fullscreen Optimizations", self.disable_fullscreen_opt)
        self._make_button(scroll, "🔌   Включить HAGS (GPU Scheduling)", lambda: self.set_hags(True))
        self._make_button(scroll, "🔌   Выключить HAGS (если лаги)", lambda: self.set_hags(False))
        self._make_button(scroll, "🚀   Запустить Fortnite с высоким приоритетом", self.launch_high_priority)

    def _build_net_tab(self, parent):
        container = ctk.CTkFrame(parent, fg_color=COLORS["bg"], bg_color=COLORS["bg"])
        container.pack(fill="both", expand=True, padx=2, pady=2)

        ctk.CTkLabel(container, text="НАСТРОЙКА DNS СЕРВЕРОВ",
                     font=ctk.CTkFont("Segoe UI", 8, "bold"),
                     text_color=COLORS["muted"]).pack(anchor="w", pady=(10, 6))

        presets_frame = ctk.CTkFrame(container, fg_color="transparent")
        presets_frame.pack(fill="x", pady=(0, 12))

        self._make_small_btn(presets_frame, "Сбросить (Авто)", self.reset_dns, danger=True).pack(side="left",
                                                                                                 padx=(0, 6))
        self._make_small_btn(presets_frame, "Google DNS", lambda: self.set_dns("8.8.8.8", "8.8.4.4")).pack(side="left",
                                                                                                           padx=(0, 6))
        self._make_small_btn(presets_frame, "Cloudflare", lambda: self.set_dns("1.1.1.1", "1.0.0.1")).pack(side="left",
                                                                                                           padx=(0, 6))
        self._make_small_btn(presets_frame, "Quad9", lambda: self.set_dns("9.9.9.9", "149.112.112.112")).pack(
            side="left")

        ctk.CTkLabel(container, text="СВОЙ DNS-СЕРВЕР",
                     font=ctk.CTkFont("Segoe UI", 8, "bold"),
                     text_color=COLORS["muted"]).pack(anchor="w", pady=(10, 6))

        dns_frame = ctk.CTkFrame(container, fg_color="transparent")
        dns_frame.pack(fill="x", pady=(0, 10))

        ctk.CTkLabel(dns_frame, text="Основной:", font=ctk.CTkFont("Segoe UI", 8),
                     text_color=COLORS["text"]).pack(side="left", padx=(0, 4))
        self.dns_primary = ctk.CTkEntry(dns_frame, width=140, height=28,
                                        font=ctk.CTkFont("Consolas", 9), justify="center",
                                        fg_color=COLORS["input_bg"], text_color=COLORS["input_text"], corner_radius=4)
        self.dns_primary.pack(side="left", padx=(0, 10))

        ctk.CTkLabel(dns_frame, text="Альтернативный:", font=ctk.CTkFont("Segoe UI", 8),
                     text_color=COLORS["text"]).pack(side="left", padx=(0, 4))
        self.dns_alt = ctk.CTkEntry(dns_frame, width=140, height=28,
                                    font=ctk.CTkFont("Consolas", 9), justify="center",
                                    fg_color=COLORS["input_bg"], text_color=COLORS["input_text"], corner_radius=4)
        self.dns_alt.pack(side="left")

        apply_frame = ctk.CTkFrame(container, fg_color="transparent")
        apply_frame.pack(fill="x", pady=(6, 10))
        self._make_small_btn(apply_frame, "Применить свой DNS", self.apply_custom_dns).pack(side="left")
        ctk.CTkLabel(apply_frame, text="⚠️ Требуются права Администратора",
                     font=ctk.CTkFont("Segoe UI", 7),
                     text_color=COLORS["muted"]).pack(side="left", padx=10)

        ctk.CTkLabel(container, text="ОТКЛЮЧЕНИЕ АЛГОРИТМА НЕЙГЛА (Nagle)",
                     font=ctk.CTkFont("Segoe UI", 8, "bold"),
                     text_color=COLORS["muted"]).pack(anchor="w", pady=(18, 6))
        nagle_frame = ctk.CTkFrame(container, fg_color="transparent")
        nagle_frame.pack(fill="x", pady=(0, 8))
        self._make_small_btn(nagle_frame, "Отключить (TcpAckFrequency=1, TCPNoDelay=1)",
                             self.disable_nagle, danger=True).pack(side="left", padx=(0, 6))
        self._make_small_btn(nagle_frame, "Восстановить (удалить ключи)",
                             self.restore_nagle).pack(side="left")
        ctk.CTkLabel(container,
                     text="⚠️ Помогает только для игр на TCP (некоторые MMO). Для Fortnite (UDP) эффекта нет.",
                     font=ctk.CTkFont("Segoe UI", 7),
                     text_color=COLORS["muted"]).pack(anchor="w")

        ctk.CTkLabel(container, text="СНИЖЕНИЕ ПИНГА (TCP/IP)",
                     font=ctk.CTkFont("Segoe UI", 8, "bold"),
                     text_color=COLORS["muted"]).pack(anchor="w", pady=(18, 6))

        ping_frame = ctk.CTkFrame(container, fg_color="transparent")
        ping_frame.pack(fill="x", pady=(0, 8))
        self._make_small_btn(ping_frame, "Применить низкий пинг (netsh)",
                             self.apply_low_ping_tweaks).pack(side="left", padx=(0, 6))
        self._make_small_btn(ping_frame, "Сбросить TCP на стандарт",
                             self.restore_default_tcp).pack(side="left")

        ctk.CTkLabel(container, text="IPv6 (если есть скачки пинга)",
                     font=ctk.CTkFont("Segoe UI", 8, "bold"),
                     text_color=COLORS["muted"]).pack(anchor="w", pady=(12, 6))
        ipv6_frame = ctk.CTkFrame(container, fg_color="transparent")
        ipv6_frame.pack(fill="x", pady=(0, 8))
        self._make_small_btn(ipv6_frame, "Отключить IPv6",
                             self.disable_ipv6_for_gaming, danger=True).pack(side="left", padx=(0, 6))
        self._make_small_btn(ipv6_frame, "Включить IPv6", self.enable_ipv6).pack(side="left")

    # ─────────────────────────────────────────────────────────────
    # Фабрики
    # ─────────────────────────────────────────────────────────────
    def _make_button(self, parent, text, command, danger=False):
        if danger:
            bg, hover, fg = COLORS["danger_bg"], COLORS["danger_hover"], COLORS["text"]
        else:
            bg, hover, fg = COLORS["btn_bg"], COLORS["btn_hover"], COLORS["btn_text"]

        def wrapped():
            try:
                btn.configure(border_width=2, border_color=COLORS["border"])
            except Exception:
                pass
            self.root.after(140, lambda: self._safe_reset_border(btn))
            self.root.after(110, command)

        btn = ctk.CTkButton(parent, text=text, font=ctk.CTkFont("Segoe UI", 9, "bold"),
                            fg_color=bg, text_color=fg, hover_color=hover,
                            height=34, corner_radius=6, anchor="w",
                            border_width=0, border_color=COLORS["border"],
                            command=wrapped)
        btn.pack(fill="x", pady=3)
        return btn

    def _make_small_btn(self, parent, text, command, danger=False):
        if danger:
            bg, hover, fg = COLORS["danger_bg"], COLORS["danger_hover"], COLORS["text"]
        else:
            bg, hover, fg = COLORS["btn_bg"], COLORS["btn_hover"], COLORS["btn_text"]

        def wrapped():
            try:
                btn.configure(border_width=2, border_color=COLORS["border"])
            except Exception:
                pass
            self.root.after(140, lambda: self._safe_reset_border(btn))
            self.root.after(90, command)

        btn = ctk.CTkButton(parent, text=text, font=ctk.CTkFont("Segoe UI", 8, "bold"),
                            fg_color=bg, text_color=fg, hover_color=hover,
                            height=28, width=110, corner_radius=4,
                            border_width=0, border_color=COLORS["border"],
                            command=wrapped)
        return btn

    def _safe_reset_border(self, btn):
        try:
            if btn.winfo_exists():
                btn.configure(border_width=0, border_color=COLORS["border"])
        except Exception:
            pass

    def _on_launch_click(self):
        self.launch_epic()

    # ─────────────────────────────────────────────────────────────
    # Пакетная оптимизация
    # ─────────────────────────────────────────────────────────────
    def apply_all_optimizations(self):
        if getattr(self, "_batch_running", False):
            return
        confirm = ctk.CTkToplevel(self.root)
        confirm.title("Подтверждение")
        confirm.geometry("520x260")
        confirm.resizable(False, False)
        confirm.configure(fg_color=COLORS["bg"])
        confirm.transient(self.root)
        confirm.grab_set()
        confirm.update_idletasks()
        x = (confirm.winfo_screenwidth() // 2) - 260
        y = (confirm.winfo_screenheight() // 2) - 130
        confirm.geometry(f"520x260+{x}+{y}")

        ctk.CTkLabel(confirm, text="⚠️ ВНИМАНИЕ",
                     font=ctk.CTkFont("Segoe UI", 14, "bold"),
                     text_color=COLORS["text"]).pack(pady=(20, 5))
        ctk.CTkLabel(confirm,
                     text="Будут применены ВСЕ оптимизации из вкладок\n«Перед игрой» и «Сеть»:\nочистка кэша и RAM, твики CPU/GPU, сетевые настройки,\nснижение задержки ввода, отключение IPv6 и Nagle.\nБудут закрыты фоновые программы и сброшены протоколы.\nРекомендуется создать точку восстановления.",
                     font=ctk.CTkFont("Segoe UI", 9),
                     text_color=COLORS["muted"], justify="center").pack(pady=(0, 15))

        btn_frame = ctk.CTkFrame(confirm, fg_color="transparent")
        btn_frame.pack(fill="x", padx=16)

        def start_batch():
            confirm.destroy()
            self._start_batch_processing()

        ctk.CTkButton(btn_frame, text="Да, применить всё",
                      font=ctk.CTkFont("Segoe UI", 9, "bold"),
                      fg_color=COLORS["btn_bg"], text_color=COLORS["btn_text"],
                      hover_color=COLORS["btn_hover"], height=32, corner_radius=6,
                      command=start_batch).pack(side="left", expand=True, fill="x", padx=(0, 5))
        ctk.CTkButton(btn_frame, text="Отмена",
                      font=ctk.CTkFont("Segoe UI", 9, "bold"),
                      fg_color=COLORS["panel"], text_color=COLORS["text"],
                      hover_color=COLORS["hover_dark_soft"], height=32, corner_radius=6,
                      command=confirm.destroy).pack(side="right", expand=True, fill="x", padx=(5, 0))

    def _start_batch_processing(self):
        self._batch_running = True
        self.status.configure(text="●  Применение всех настроек...", text_color=COLORS["text"])
        self.log("=== ЗАПУСК ПОЛНОЙ ПАКЕТНОЙ ОПТИМИЗАЦИИ ===")

        def run_batch():
            tasks = [
                ("Создание точки восстановления", self.create_restore_point),
                ("Очистка кэша Windows и Fortnite", self.clear_cache),
                ("Очистка Standby List (RAM)", self.clear_standby_memory),
                ("Очистка кэша DNS", self.flush_dns),
                ("Очистка буфера обмена", self.clear_clipboard),
                ("Очистка Prefetch", self.clear_prefetch),
                ("Схема высокой производительности", self.set_high_performance),
                ("Отключение Game DVR", self.disable_game_dvr),
                ("Отключение служб (DiagTrack, SysMain, WSearch)", self.disable_services),
                ("Отключение Core Parking", self.disable_core_parking),
                ("Агрессивный режим CPU", self.set_aggressive_cpu),
                ("Отключение визуальных эффектов", self.disable_visual_effects),
                ("Оптимизация TCP (autotuning, timestamps)", self.optimize_tcp),
                ("Включение Game Mode", self.enable_game_mode),
                ("Снижение задержки клавиатуры", self.disable_keyboard_delay),
                ("Отключение акселерации мыши", self.disable_mouse_acceleration),
                ("Понижение Timer Resolution (0.5 мс)", self.set_timer_res),
                ("Сетевые твики для низкого пинга (netsh)", self.apply_low_ping_tweaks),
                ("Отключение алгоритма Нейгла", self.disable_nagle),
                ("Закрытие фоновых программ", self.kill_processes),
                ("Сброс Winsock", self.reset_winsock),
                ("Полный сброс сети (Winsock + IP)", self.full_network_reset),
                ("Отключение IPv6 (если есть скачки пинга)", self.disable_ipv6_for_gaming),
            ]

            for name, func in tasks:
                self.root.after(0, lambda n=name: self.log(f"▶ {n}..."))
                try:
                    func()
                except Exception as e:
                    self.root.after(0, lambda err=e: self.log(f"❌ Ошибка: {err}"))
                time.sleep(0.6)

            self.root.after(0, self._finish_batch)

        threading.Thread(target=run_batch, daemon=True).start()

    def _finish_batch(self):
        self._batch_running = False
        self.log("=== ПОЛНАЯ ПАКЕТНАЯ ОПТИМИЗАЦИЯ ЗАВЕРШЕНА ===")
        self.log("⚠️ Обязательно перезагрузите ПК: часть твиков (Nagle, IPv6, HPET, HAGS) применяется только после ребута.")
        self.status.configure(text="●  Все оптимизации применены", text_color=COLORS["success"])

    # ─────────────────────────────────────────────────────────────
    # Низкоуровневые функции
    # ─────────────────────────────────────────────────────────────

    def clear_standby_memory(self):
        self.log("Очистка Standby List (кэш RAM)...")
        if not self.admin_status:
            self.log("Требуются права Администратора.")
            return
        ok = clear_standby_list()
        if ok:
            self.log("Standby List успешно очищен.")
            self.status.configure(text="●  Standby List очищен", text_color=COLORS["success"])
        else:
            self.log("Не удалось очистить Standby List (возможно, уже пуст или нет прав).")

    def set_timer_res(self):
        self.log("Понижение Timer Resolution...")
        actual = set_timer_resolution(0.5)
        if actual is not None:
            self._timer_active = True
            self.log(f"Timer Resolution установлен: {actual:.2f} мс.")
            self.status.configure(text=f"●  Таймер: {actual:.2f} мс", text_color=COLORS["success"])
        else:
            self.log("Не удалось изменить Timer Resolution (нужны права?).")

    def reset_timer_res(self):
        self.log("Сброс Timer Resolution...")
        reset_timer_resolution()
        self._timer_active = False
        self.log("Timer Resolution сброшен.")
        self.status.configure(text="●  Таймер: сброшен", text_color=COLORS["muted"])

    def check_hpet(self):
        self.log("Проверка HPET...")
        try:
            res = subprocess.run(["bcdedit", "/enum", "{current}"],
                                 capture_output=True, text=True,
                                 creationflags=subprocess.CREATE_NO_WINDOW)
            output = res.stdout.lower()
            if "useplatformclock" in output:
                if "yes" in output or "true" in output:
                    self.log("HPET включён (useplatformclock=true). Рекомендуется отключить.")
                else:
                    self.log("HPET отключён (useplatformclock=false). Всё в порядке.")
            else:
                self.log("Параметр useplatformclock не задан (используется значение по умолчанию).")
            self.status.configure(text="●  HPET проверен", text_color=COLORS["success"])
        except Exception as e:
            self.log(f"Ошибка проверки HPET: {e}")

    def disable_hpet(self):
        self.log("Отключение HPET...")
        if not self.admin_status:
            self.log("Требуются права Администратора.")
            return
        try:
            res = subprocess.run(["bcdedit", "/set", "useplatformclock", "false"],
                                 capture_output=True, text=True,
                                 creationflags=subprocess.CREATE_NO_WINDOW)
            if res.returncode == 0:
                self.log("HPET отключён. ТРЕБУЕТСЯ ПЕРЕЗАГРУЗКА.")
                self.status.configure(text="●  HPET отключён (нужна перезагрузка)", text_color=COLORS["error"])
            else:
                self.log(f"Ошибка: {res.stderr.strip()}")
        except Exception as e:
            self.log(f"Ошибка: {e}")

    def create_restore_point(self):
        self.log("Создание точки восстановления...")
        if not self.admin_status:
            self.log("Требуются права Администратора.")
            return
        try:
            subprocess.run(["powershell", "-Command",
                            "Enable-ComputerRestore -Drive 'C:\\'"],
                           capture_output=True, creationflags=subprocess.CREATE_NO_WINDOW)
            res = subprocess.run(
                ["powershell", "-Command",
                 "Checkpoint-Computer -Description 'FortniteOptimizer' -RestorePointType 'MODIFY_SETTINGS'"],
                capture_output=True, text=True,
                creationflags=subprocess.CREATE_NO_WINDOW)
            if res.returncode == 0:
                self.log("Точка восстановления создана успешно.")
                self.status.configure(text="●  Точка восстановления создана", text_color=COLORS["success"])
            else:
                self.log(f"Не удалось создать точку: {res.stderr.strip()}")
        except Exception as e:
            self.log(f"Ошибка: {e}")

    def suspend_background_processes(self):
        self.log("Заморозка фоновых процессов (Suspend)...")
        procs = ["chrome.exe", "msedge.exe", "opera.exe", "browser.exe",
                 "Discord.exe", "Steam.exe", "Telegram.exe", "Spotify.exe",
                 "OneDrive.exe", "Skype.exe", "YourPhone.exe"]
        count = 0
        for name in procs:
            for pid in get_pid_by_name(name):
                if suspend_process(pid):
                    if pid not in self.SUSPENDED_PIDS:
                        self.SUSPENDED_PIDS.append(pid)
                    count += 1
                    self.log(f"  Приостановлен: {name} (PID {pid})")
        if count:
            self.log(f"Заморожено процессов: {count}.")
            self.status.configure(text=f"●  Заморожено: {count}", text_color=COLORS["success"])
        else:
            self.log("Активных процессов для заморозки не найдено.")

    def resume_background_processes(self):
        self.log("Разморозка процессов (Resume)...")
        count = 0
        for pid in list(self.SUSPENDED_PIDS):
            if resume_process(pid):
                count += 1
                self.log(f"  Возобновлён PID {pid}")
            self.SUSPENDED_PIDS.remove(pid)
        if count:
            self.log(f"Возобновлено процессов: {count}.")
            self.status.configure(text=f"●  Возобновлено: {count}", text_color=COLORS["success"])
        else:
            self.log("Нет приостановленных процессов.")

    def disable_nagle(self):
        self.log("Отключение алгоритма Нейгла...")
        if not self.admin_status:
            self.log("Требуются права Администратора.")
            return
        try:
            res = subprocess.run(
                ["powershell", "-Command",
                 "Get-NetAdapter | Where-Object Status -eq 'Up' | Select-Object -ExpandProperty InterfaceGuid"],
                capture_output=True, text=True, creationflags=subprocess.CREATE_NO_WINDOW)
            guids = [g.strip() for g in res.stdout.splitlines() if g.strip()]
            if not guids:
                self.log("Не найдено активных интерфейсов.")
                return
            for guid in guids:
                base = f"HKLM\\SYSTEM\\CurrentControlSet\\Services\\Tcpip\\Parameters\\Interfaces\\{guid}"
                subprocess.run(["reg", "add", base, "/v", "TcpAckFrequency",
                                "/t", "REG_DWORD", "/d", "1", "/f"],
                               capture_output=True, creationflags=subprocess.CREATE_NO_WINDOW)
                subprocess.run(["reg", "add", base, "/v", "TCPNoDelay",
                                "/t", "REG_DWORD", "/d", "1", "/f"],
                               capture_output=True, creationflags=subprocess.CREATE_NO_WINDOW)
                self.log(f"  Настройки применены для GUID: {guid[:8]}...")
            self.log("Алгоритм Нейгла отключён. ТРЕБУЕТСЯ ПЕРЕЗАГРУЗКА.")
            self.status.configure(text="●  Nagle отключён (нужна перезагрузка)", text_color=COLORS["error"])
        except Exception as e:
            self.log(f"Ошибка: {e}")

    def restore_nagle(self):
        self.log("Восстановление алгоритма Нейгла...")
        if not self.admin_status:
            self.log("Требуются права Администратора.")
            return
        try:
            res = subprocess.run(
                ["powershell", "-Command",
                 "Get-NetAdapter | Where-Object Status -eq 'Up' | Select-Object -ExpandProperty InterfaceGuid"],
                capture_output=True, text=True, creationflags=subprocess.CREATE_NO_WINDOW)
            guids = [g.strip() for g in res.stdout.splitlines() if g.strip()]
            for guid in guids:
                base = f"HKLM\\SYSTEM\\CurrentControlSet\\Services\\Tcpip\\Parameters\\Interfaces\\{guid}"
                subprocess.run(["reg", "delete", base, "/v", "TcpAckFrequency", "/f"],
                               capture_output=True, creationflags=subprocess.CREATE_NO_WINDOW)
                subprocess.run(["reg", "delete", base, "/v", "TCPNoDelay", "/f"],
                               capture_output=True, creationflags=subprocess.CREATE_NO_WINDOW)
                self.log(f"  Ключи удалены для GUID: {guid[:8]}...")
            self.log("Настройки Нейгла восстановлены (по умолчанию). ТРЕБУЕТСЯ ПЕРЕЗАГРУЗКА.")
        except Exception as e:
            self.log(f"Ошибка: {e}")

    def disable_keyboard_delay(self):
        self.log("Отключение задержки клавиатуры (Filter Keys)...")
        try:
            subprocess.run(["reg", "add",
                            "HKCU\\Control Panel\\Accessibility\\Keyboard Response",
                            "/v", "Flags", "/t", "REG_SZ", "/d", "126", "/f"],
                           stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL,
                           creationflags=subprocess.CREATE_NO_WINDOW)
            subprocess.run(["reg", "add",
                            "HKCU\\Control Panel\\Accessibility\\Keyboard Response",
                            "/v", "DelayBeforeAcceptance", "/t", "REG_SZ", "/d", "0", "/f"],
                           stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL,
                           creationflags=subprocess.CREATE_NO_WINDOW)
            subprocess.run(["reg", "add",
                            "HKCU\\Control Panel\\Accessibility\\Keyboard Response",
                            "/v", "AutoRepeatDelay", "/t", "REG_SZ", "/d", "200", "/f"],
                           stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL,
                           creationflags=subprocess.CREATE_NO_WINDOW)
            subprocess.run(["reg", "add",
                            "HKCU\\Control Panel\\Accessibility\\Keyboard Response",
                            "/v", "AutoRepeatRate", "/t", "REG_SZ", "/d", "6", "/f"],
                           stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL,
                           creationflags=subprocess.CREATE_NO_WINDOW)
            subprocess.run(["reg", "add", "HKCU\\Control Panel\\Keyboard",
                            "/v", "KeyboardDelay", "/t", "REG_SZ", "/d", "0", "/f"],
                           stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL,
                           creationflags=subprocess.CREATE_NO_WINDOW)
            subprocess.run(["reg", "add", "HKCU\\Control Panel\\Keyboard",
                            "/v", "KeyboardSpeed", "/t", "REG_SZ", "/d", "31", "/f"],
                           stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL,
                           creationflags=subprocess.CREATE_NO_WINDOW)
            self.log("Задержка клавиатуры снижена. Перезайдите в систему для применения.")
            self.status.configure(text="●  Клавиатура: мин. задержка", text_color=COLORS["success"])
        except Exception as e:
            self.log(f"Ошибка: {e}")

    def restore_keyboard_delay(self):
        self.log("Восстановление стандартной задержки клавиатуры...")
        try:
            subprocess.run(["reg", "add",
                            "HKCU\\Control Panel\\Accessibility\\Keyboard Response",
                            "/v", "Flags", "/t", "REG_SZ", "/d", "127", "/f"],
                           stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL,
                           creationflags=subprocess.CREATE_NO_WINDOW)
            subprocess.run(["reg", "add", "HKCU\\Control Panel\\Keyboard",
                            "/v", "KeyboardDelay", "/t", "REG_SZ", "/d", "1", "/f"],
                           stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL,
                           creationflags=subprocess.CREATE_NO_WINDOW)
            subprocess.run(["reg", "add", "HKCU\\Control Panel\\Keyboard",
                            "/v", "KeyboardSpeed", "/t", "REG_SZ", "/d", "31", "/f"],
                           stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL,
                           creationflags=subprocess.CREATE_NO_WINDOW)
            self.log("Стандартные задержки клавиатуры восстановлены.")
        except Exception as e:
            self.log(f"Ошибка: {e}")

    def disable_mouse_acceleration(self):
        self.log("Отключение акселерации мыши...")
        try:
            subprocess.run(["reg", "add", "HKCU\\Control Panel\\Mouse",
                            "/v", "MouseSpeed", "/t", "REG_SZ", "/d", "0", "/f"],
                           stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL,
                           creationflags=subprocess.CREATE_NO_WINDOW)
            subprocess.run(["reg", "add", "HKCU\\Control Panel\\Mouse",
                            "/v", "MouseThreshold1", "/t", "REG_SZ", "/d", "0", "/f"],
                           stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL,
                           creationflags=subprocess.CREATE_NO_WINDOW)
            subprocess.run(["reg", "add", "HKCU\\Control Panel\\Mouse",
                            "/v", "MouseThreshold2", "/t", "REG_SZ", "/d", "0", "/f"],
                           stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL,
                           creationflags=subprocess.CREATE_NO_WINDOW)
            self.log("Акселерация мыши отключена. Перезайдите в систему.")
            self.status.configure(text="●  Мышь: без акселерации", text_color=COLORS["success"])
        except Exception as e:
            self.log(f"Ошибка: {e}")

    def apply_low_ping_tweaks(self):
        self.log("Применение сетевых твиков для низкого пинга...")
        if not self.admin_status:
            self.log("Требуются права Администратора.")
            return
        cmds = [
            ["netsh", "int", "tcp", "set", "heuristics", "disabled"],
            ["netsh", "int", "tcp", "set", "global", "rss=enabled"],
            ["netsh", "int", "tcp", "set", "global", "timestamps=disabled"],
            ["netsh", "int", "tcp", "set", "global", "autotuninglevel=restricted"],
            ["netsh", "int", "tcp", "set", "global", "ecncapability=disabled"],
        ]
        ok = 0
        for cmd in cmds:
            r = subprocess.run(cmd, stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL,
                               creationflags=subprocess.CREATE_NO_WINDOW)
            if r.returncode == 0:
                ok += 1
        self.log(f"Применено твиков: {ok}/{len(cmds)}.")
        self.log("Рекомендуется перезагрузка для полного применения.")
        self.status.configure(text="●  Сетевые твики применены", text_color=COLORS["success"])

    def restore_default_tcp(self):
        self.log("Сброс TCP-настроек на стандартные...")
        if not self.admin_status:
            self.log("Требуются права Администратора.")
            return
        cmds = [
            ["netsh", "int", "tcp", "set", "heuristics", "enabled"],
            ["netsh", "int", "tcp", "set", "global", "rss=default"],
            ["netsh", "int", "tcp", "set", "global", "timestamps=default"],
            ["netsh", "int", "tcp", "set", "global", "autotuninglevel=normal"],
            ["netsh", "int", "tcp", "set", "global", "ecncapability=default"],
        ]
        for cmd in cmds:
            subprocess.run(cmd, stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL,
                           creationflags=subprocess.CREATE_NO_WINDOW)
        self.log("TCP-настройки сброшены на стандартные.")

    def disable_ipv6_for_gaming(self):
        self.log("Отключение IPv6...")
        if not self.admin_status:
            self.log("Требуются права Администратора.")
            return
        try:
            subprocess.run(["netsh", "interface", "ipv6", "set", "state", "disable"],
                           stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL,
                           creationflags=subprocess.CREATE_NO_WINDOW)
            self.log("IPv6 отключён. Перезагрузите ПК для применения.")
            self.status.configure(text="●  IPv6 отключён (нужна перезагрузка)", text_color=COLORS["error"])
        except Exception as e:
            self.log(f"Ошибка: {e}")

    def enable_ipv6(self):
        self.log("Включение IPv6...")
        if not self.admin_status:
            self.log("Требуются права Администратора.")
            return
        subprocess.run(["netsh", "interface", "ipv6", "set", "state", "enable"],
                       stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL,
                       creationflags=subprocess.CREATE_NO_WINDOW)
        self.log("IPv6 включён. Перезагрузите ПК.")

    # ─────────────────────────────────────────────────────────────
    # Остальные методы
    # ─────────────────────────────────────────────────────────────

    def _show_admin_warning(self):
        win = ctk.CTkToplevel(self.root)
        win.title("Внимание")
        win.geometry("440x220")
        win.resizable(False, False)
        win.configure(fg_color=COLORS["bg"])
        win.transient(self.root)
        win.grab_set()
        win.update_idletasks()
        x = (win.winfo_screenwidth() // 2) - 220
        y = (win.winfo_screenheight() // 2) - 110
        win.geometry(f"440x220+{x}+{y}")
        try:
            win.attributes("-alpha", 0.0)

            def fade_in(i=0, frames=14):
                if i > frames:
                    try:
                        win.attributes("-alpha", 1.0)
                    except Exception:
                        pass
                    return
                try:
                    win.attributes("-alpha", ease_out_quart(i / frames))
                except Exception:
                    return
                self.root.after(20, lambda: fade_in(i + 1, frames))

            fade_in()
        except Exception:
            pass
        ctk.CTkLabel(win, text="⚠️  Требуются права Администратора",
                     font=ctk.CTkFont("Segoe UI", 13, "bold"),
                     text_color=COLORS["text"]).pack(pady=(24, 10))
        ctk.CTkLabel(win,
                     text="Для полноценной работы (закрытие игры, смена DNS,\nсхема питания) программе нужны права Администратора.",
                     font=ctk.CTkFont("Segoe UI", 9),
                     text_color=COLORS["muted"], justify="center").pack(pady=(0, 24))
        btn_frame = ctk.CTkFrame(win, fg_color="transparent")
        btn_frame.pack(fill="x", padx=18, pady=(0, 18))
        ctk.CTkButton(btn_frame, text="Перезапустить от Админа",
                      font=ctk.CTkFont("Segoe UI", 9, "bold"),
                      fg_color=COLORS["btn_bg"], text_color=COLORS["btn_text"],
                      hover_color=COLORS["btn_hover"], height=34, corner_radius=6,
                      command=lambda: self.restart_as_admin(win)).pack(side="left", expand=True, fill="x", padx=(0, 8))
        ctk.CTkButton(btn_frame, text="Продолжить без прав",
                      font=ctk.CTkFont("Segoe UI", 9, "bold"),
                      fg_color=COLORS["panel"], text_color=COLORS["text"],
                      hover_color=COLORS["hover_dark_soft"], height=34, corner_radius=6,
                      command=win.destroy).pack(side="right", expand=True, fill="x", padx=(8, 0))
        win.protocol("WM_DELETE_WINDOW", win.destroy)

    def restart_as_admin(self, window=None):
        try:
            if getattr(sys, 'frozen', False):
                exe_path = sys.executable
                params = ""
            else:
                python_dir = os.path.dirname(sys.executable)
                exe_path = os.path.join(python_dir, "pythonw.exe")
                if not os.path.exists(exe_path):
                    exe_path = sys.executable
                params = f'"{os.path.abspath(sys.argv[0])}"'
            ctypes.windll.shell32.ShellExecuteW(None, "runas", exe_path, params, None, 1)
            if window:
                window.destroy()
            self.root.destroy()
        except Exception as e:
            self.log(f"Ошибка перезапуска: {e}")

    def launch_epic(self):
        if self.is_launching:
            return
        self.log("Запуск Fortnite...")
        self.status.configure(text="●  Запуск...", text_color=COLORS["text"])
        self.epic_btn.pack_forget()
        self.cancel_btn.pack(fill="x", pady=(14, 10))
        self.is_launching = True
        self.seconds_left = 60
        self.cancel_btn.configure(text=f"⏹   ОТМЕНИТЬ ЗАПУСК ({self.seconds_left}с)")
        uri = "com.epicgames.launcher://apps/fn%3A4fe75bbc5a674f4f9b356b5c90567da5%3AFortnite?action=launch&silent=true"
        try:
            os.startfile(uri)
            self.log("Команда отправлена. Ожидание загрузки игры...")
            self.status.configure(text="●  Загрузка игры...", text_color=COLORS["success"])
            self._update_countdown()
        except Exception as e:
            self.log(f"Ошибка: {e}")
            self.status.configure(text="●  Ошибка", text_color=COLORS["error"])
            self._reset_launch_buttons()

    def launch_high_priority(self):
        if not self.admin_status:
            self.log("ОШИБКА: нужны права Администратора для высокого приоритета.")
            return
        possible = [
            os.path.join(os.environ.get("PROGRAMFILES", ""), "Epic Games", "Fortnite", "FortniteGame", "Binaries",
                         "Win64", "FortniteClient-Win64-Shipping.exe"),
            os.path.join(os.environ.get("PROGRAMFILES(X86)", ""), "Epic Games", "Fortnite", "FortniteGame", "Binaries",
                         "Win64", "FortniteClient-Win64-Shipping.exe"),
        ]
        found = None
        for p in possible:
            if os.path.exists(p):
                found = p
                break
        if not found:
            self.log("Не удалось найти FortniteClient-Win64-Shipping.exe.")
            return
        try:
            subprocess.run(["cmd", "/c", "start", "", "/high", found],
                           creationflags=subprocess.CREATE_NO_WINDOW)
            self.log("Fortnite запущен с высоким приоритетом.")
            self.status.configure(text="●  Высокий приоритет", text_color=COLORS["success"])
        except Exception as e:
            self.log(f"Ошибка запуска: {e}")

    def _update_countdown(self):
        if not self.is_launching:
            return
        self.seconds_left -= 1
        if self.seconds_left > 0:
            self.cancel_btn.configure(text=f"⏹   ОТМЕНИТЬ ЗАПУСК ({self.seconds_left}с)")
            self.countdown_job = self.root.after(1000, self._update_countdown)
        else:
            self.log("Игра загружается. Закрытие оптимизатора...")
            self._fade_out_window(on_done=self.root.destroy)

    def cancel_launch(self):
        if not self.is_launching:
            return
        if self.countdown_job:
            self.root.after_cancel(self.countdown_job)
            self.countdown_job = None
        self.is_launching = False
        if not self.admin_status:
            self.log("ОШИБКА: Для закрытия игры нужны права Администратора!")
            self.status.configure(text="●  Ошибка: нужны права Админа", text_color=COLORS["error"])
            self._reset_launch_buttons()
            return
        self.log("Принудительное закрытие процессов...")
        self.status.configure(text="●  Закрытие игры...", text_color=COLORS["error"])
        self.root.update()
        procs = ["FortniteClient-Win64-Shipping.exe", "FortniteLauncher.exe",
                 "EpicGamesLauncher.exe", "EpicWebHelper.exe",
                 "EasyAntiCheat.exe", "EasyAntiCheat_EOS.exe",
                 "EpicOnlineServices.exe", "BattleEye.exe"]
        killed = 0
        for p in procs:
            if subprocess.run(["taskkill", "/F", "/T", "/IM", p],
                              stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL,
                              creationflags=subprocess.CREATE_NO_WINDOW).returncode == 0:
                killed += 1
                self.log(f"Завершён процесс: {p}")
        self.log(f"Успешно закрыто процессов: {killed}." if killed else "Активных процессов не найдено.")
        self.status.configure(text="●  Готов к работе", text_color=COLORS["success"])
        self._reset_launch_buttons()

    def _reset_launch_buttons(self):
        self.is_launching = False
        if self.countdown_job:
            self.root.after_cancel(self.countdown_job)
            self.countdown_job = None
        self.cancel_btn.pack_forget()
        self.epic_btn.pack(fill="x", pady=(14, 10))

    def _get_active_adapters(self):
        adapters = []
        try:
            res = subprocess.run(
                ["powershell", "-Command",
                 "Get-NetAdapter | Where-Object Status -eq 'Up' | Select-Object -ExpandProperty Name"],
                capture_output=True, text=True, creationflags=subprocess.CREATE_NO_WINDOW)
            if res and res.stdout:
                for line in res.stdout.splitlines():
                    name = line.strip()
                    if name and name.lower() != "name":
                        adapters.append(name)
        except Exception as e:
            self.log(f"Ошибка получения адаптеров: {e}")
        if not adapters:
            try:
                result = subprocess.run(["netsh", "interface", "show", "interface"],
                                        capture_output=True, text=True, creationflags=subprocess.CREATE_NO_WINDOW)
                if result and result.stdout:
                    for line in result.stdout.splitlines():
                        parts = line.split()
                        if len(parts) >= 4 and parts[0] in ("Enabled", "Connected", "Подключен", "Включен"):
                            name = " ".join(parts[3:])
                            if name:
                                adapters.append(name)
            except Exception as e:
                self.log(f"Ошибка получения адаптеров: {e}")
        return adapters

    def set_dns(self, primary, alt):
        adapters = self._get_active_adapters()
        if not adapters:
            self.log("Не найдено активных сетевых адаптеров.")
            return
        self.log(f"Применение DNS {primary} / {alt}...")
        success = 0
        for adapter in adapters:
            try:
                r1 = subprocess.run(
                    ["netsh", "interface", "ip", "set", "dns", f"name={adapter}", "static", primary, "primary"],
                    stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL, creationflags=subprocess.CREATE_NO_WINDOW)
                if r1.returncode == 0:
                    success += 1
                    self.log(f"  DNS применён для: {adapter}")
                else:
                    self.log(f"  Ошибка для {adapter}: нужны права администратора")
                if alt:
                    subprocess.run(["netsh", "interface", "ip", "add", "dns", f"name={adapter}", alt, "index=2"],
                                   stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL,
                                   creationflags=subprocess.CREATE_NO_WINDOW)
            except Exception as e:
                self.log(f"  Ошибка для {adapter}: {e}")
        if success:
            self.log(f"Готово! DNS применён для {success} адаптеров.")
            self.status.configure(text=f"●  DNS: {primary}", text_color=COLORS["success"])
            self.flush_dns()
        else:
            self.log("Не удалось применить DNS. Нужны права Администратора.")
            self.status.configure(text="●  Ошибка DNS", text_color=COLORS["error"])

    def reset_dns(self):
        adapters = self._get_active_adapters()
        if not adapters:
            self.log("Не найдено активных сетевых адаптеров.")
            return
        self.log("Сброс DNS на автоматический (DHCP)...")
        success = 0
        for adapter in adapters:
            try:
                res = subprocess.run(["netsh", "interface", "ip", "set", "dns", f"name={adapter}", "source=dhcp"],
                                     stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL,
                                     creationflags=subprocess.CREATE_NO_WINDOW)
                if res.returncode == 0:
                    success += 1
                    self.log(f"  DNS сброшен для: {adapter}")
                else:
                    self.log(f"  Ошибка для {adapter}: нужны права администратора")
            except Exception as e:
                self.log(f"  Ошибка для {adapter}: {e}")
        if success:
            self.log("DNS успешно сброшен на автоматический.")
            self.status.configure(text="●  DNS: Авто", text_color=COLORS["success"])
            self.flush_dns()
        else:
            self.log("Ошибка сброса. Нужны права Администратора.")

    def apply_custom_dns(self):
        primary = self.dns_primary.get().strip()
        alt = self.dns_alt.get().strip()
        if not primary:
            self.log("Ошибка: введите хотя бы основной DNS.")
            return
        if not all(c in "0123456789." for c in primary):
            self.log("Ошибка: неверный формат основного DNS.")
            return
        self.set_dns(primary, alt if alt else "")

    def _get_config_path(self):
        return os.path.join(os.environ.get("LOCALAPPDATA", ""),
                            "FortniteGame", "Saved", "Config", "WindowsClient", "GameUserSettings.ini")

    def _update_ini(self, updates: dict):
        path = self._get_config_path()
        if not os.path.exists(path):
            self.log("Ошибка: GameUserSettings.ini не найден. Запустите игру хотя бы раз.")
            return False
        try:
            subprocess.run(["attrib", "-R", path], stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL,
                           creationflags=subprocess.CREATE_NO_WINDOW)
            with open(path, "r", encoding="utf-8") as f:
                lines = f.readlines()
            new_lines = []
            in_scalability = False
            applied = {k: False for k in updates}
            for line in lines:
                stripped = line.strip()
                if stripped.startswith("[") and stripped.endswith("]"):
                    in_scalability = (stripped == "[ScalabilityGroups]")
                matched = False
                for key, val in updates.items():
                    if stripped.startswith(f"{key}=") or stripped.startswith(f"{key} ="):
                        new_lines.append(f"{key}={val}\n")
                        applied[key] = True
                        matched = True
                        break
                if not matched:
                    new_lines.append(line)
                if in_scalability and stripped == "":
                    for key, val in updates.items():
                        if not applied[key]:
                            new_lines.insert(len(new_lines) - 1, f"{key}={val}\n")
                            applied[key] = True
                    in_scalability = False
            if not all(applied.values()):
                new_lines.append("\n[ScalabilityGroups]\n")
                for key, val in updates.items():
                    if not applied[key]:
                        new_lines.append(f"{key}={val}\n")
            with open(path, "w", encoding="utf-8") as f:
                f.writelines(new_lines)
            subprocess.run(["attrib", "+R", path], stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL,
                           creationflags=subprocess.CREATE_NO_WINDOW)
            return True
        except Exception as e:
            self.log(f"Ошибка записи: {e}")
            return False

    def apply_resolution(self, w, h):
        try:
            w, h = int(w), int(h)
        except ValueError:
            self.log("Ошибка: введите целые числа для разрешения.")
            return
        updates = {"ResolutionSizeX": w, "ResolutionSizeY": h, "DesiredScreenWidth": w, "DesiredScreenHeight": h}
        if self._update_ini(updates):
            self.log(f"Разрешение экрана изменено на {w}×{h}.")
            self.status.configure(text=f"●  Разрешение: {w}×{h}", text_color=COLORS["success"])
            self.res_w.delete(0, "end"); self.res_w.insert(0, str(w))
            self.res_h.delete(0, "end"); self.res_h.insert(0, str(h))
            self.game_config["resolution_w"] = w
            self.game_config["resolution_h"] = h
            save_game_config(self.game_config)

    def apply_region(self):
        region = self.region_var.get()
        if self._update_ini({"MatchmakingRegion": region}):
            self.log(f"Регион в конфиге изменён на {region}.")
            self.status.configure(text=f"●  Регион: {region}", text_color=COLORS["success"])
            self.game_config["region"] = region
            save_game_config(self.game_config)

    def log(self, message):
        self._log_counter += 1
        tag = f"fade_{self._log_counter}"
        self.log_box.configure(state="normal")
        self.log_box.insert("end", f"  › {message}\n", tag)
        self.log_box.tag_config(tag, foreground=COLORS["panel"])
        self.log_box.see("end")
        self.log_box.configure(state="disabled")
        start = time.time()
        duration = 0.20

        def step():
            try:
                if not self.log_box.winfo_exists():
                    return
            except Exception:
                return
            t = min(1.0, (time.time() - start) / duration)
            et = ease_out_cubic(t)
            try:
                self.log_box.tag_config(tag, foreground=lerp_color(
                    COLORS["panel"], COLORS["text"], et))
            except Exception:
                return
            if t < 1.0:
                self.root.after(self.ANIM_FRAME_MS, step)
        step()

    # ─────────────────────────────────────────────────────────────
    # Оптимизации
    # ─────────────────────────────────────────────────────────────

    def disable_core_parking(self):
        self.log("Отключение Core Parking...")
        try:
            subprocess.run(["reg", "add",
                            "HKLM\\SYSTEM\\CurrentControlSet\\Control\\Power\\PowerSettings\\54533251-82be-4824-96c1-47b60b740d00\\0cc5b647-c1df-4637-891a-dec35c318583",
                            "/v", "Attributes", "/t", "REG_DWORD", "/d", "1", "/f"],
                           stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL,
                           creationflags=subprocess.CREATE_NO_WINDOW)
            subprocess.run(["powercfg", "-setacvalueindex", "SCHEME_CURRENT",
                            "54533251-82be-4824-96c1-47b60b740d00", "0cc5b647-c1df-4637-891a-dec35c318583", "100"],
                           stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL,
                           creationflags=subprocess.CREATE_NO_WINDOW)
            subprocess.run(["powercfg", "-setdcvalueindex", "SCHEME_CURRENT",
                            "54533251-82be-4824-96c1-47b60b740d00", "0cc5b647-c1df-4637-891a-dec35c318583", "100"],
                           stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL,
                           creationflags=subprocess.CREATE_NO_WINDOW)
            subprocess.run(["powercfg", "-setactive", "SCHEME_CURRENT"],
                           stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL,
                           creationflags=subprocess.CREATE_NO_WINDOW)
            self.log("Core Parking отключён. Все ядра CPU активны.")
        except Exception as e:
            self.log(f"Ошибка: {e}")

    def set_aggressive_cpu(self):
        self.log("Включение агрессивного режима CPU...")
        try:
            subprocess.run(["powercfg", "-setacvalueindex", "SCHEME_CURRENT",
                            "SUB_PROCESSOR", "PERFEPP", "0"],
                           stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL,
                           creationflags=subprocess.CREATE_NO_WINDOW)
            subprocess.run(["powercfg", "-setacvalueindex", "SCHEME_CURRENT",
                            "SUB_PROCESSOR", "PERFBOOSTMODE", "2"],
                           stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL,
                           creationflags=subprocess.CREATE_NO_WINDOW)
            subprocess.run(["powercfg", "-setactive", "SCHEME_CURRENT"],
                           stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL,
                           creationflags=subprocess.CREATE_NO_WINDOW)
            self.log("Агрессивный режим CPU включён (PERFEPP=0, Boost=Aggressive).")
        except Exception as e:
            self.log(f"Ошибка: {e}")

    def disable_visual_effects(self):
        self.log("Отключение визуальных эффектов...")
        try:
            subprocess.run(["reg", "add",
                            "HKCU\\Software\\Microsoft\\Windows\\CurrentVersion\\Explorer\\VisualEffects",
                            "/v", "VisualFXSetting", "/t", "REG_DWORD", "/d", "3", "/f"],
                           stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL,
                           creationflags=subprocess.CREATE_NO_WINDOW)
            subprocess.run(["reg", "add", "HKCU\\Control Panel\\Desktop",
                            "/v", "MenuShowDelay", "/t", "REG_SZ", "/d", "8", "/f"],
                           stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL,
                           creationflags=subprocess.CREATE_NO_WINDOW)
            subprocess.run(["reg", "add", "HKCU\\Control Panel\\Desktop",
                            "/v", "DragFullWindows", "/t", "REG_SZ", "/d", "0", "/f"],
                           stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL,
                           creationflags=subprocess.CREATE_NO_WINDOW)
            self.log("Визуальные эффекты отключены.")
        except Exception as e:
            self.log(f"Ошибка: {e}")

    def optimize_tcp(self):
        self.log("Оптимизация TCP...")
        try:
            subprocess.run(["netsh", "interface", "tcp", "set", "global", "autotuninglevel=restricted"],
                           stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL,
                           creationflags=subprocess.CREATE_NO_WINDOW)
            subprocess.run(["netsh", "int", "tcp", "set", "global", "timestamps=disabled"],
                           stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL,
                           creationflags=subprocess.CREATE_NO_WINDOW)
            self.log("TCP оптимизирован.")
        except Exception as e:
            self.log(f"Ошибка: {e}")

    def clear_prefetch(self):
        self.log("Очистка Prefetch...")
        folder = os.path.join(os.environ.get("SystemRoot", "C:\\Windows"), "Prefetch")
        deleted = 0
        try:
            for name in os.listdir(folder):
                if name.lower().endswith(".pf"):
                    try:
                        os.unlink(os.path.join(folder, name))
                        deleted += 1
                    except Exception:
                        pass
            self.log(f"Удалено файлов Prefetch: {deleted}.")
        except Exception as e:
            self.log(f"Ошибка: {e}")

    def full_network_reset(self):
        self.log("Полный сброс сети...")
        try:
            subprocess.run(["netsh", "winsock", "reset"], stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL,
                           creationflags=subprocess.CREATE_NO_WINDOW)
            subprocess.run(["netsh", "int", "ip", "reset"], stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL,
                           creationflags=subprocess.CREATE_NO_WINDOW)
            subprocess.run(["ipconfig", "/flushdns"], stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL,
                           creationflags=subprocess.CREATE_NO_WINDOW)
            self.log("Сеть сброшена. ОБЯЗАТЕЛЬНА перезагрузка!")
            self.status.configure(text="●  Требуется перезагрузка", text_color=COLORS["error"])
        except Exception as e:
            self.log(f"Ошибка: {e}")

    def enable_game_mode(self):
        self.log("Включение Game Mode...")
        try:
            subprocess.run(["reg", "add", "HKCU\\Software\\Microsoft\\GameBar",
                            "/v", "AutoGameModeEnabled", "/t", "REG_DWORD", "/d", "1", "/f"],
                           stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL,
                           creationflags=subprocess.CREATE_NO_WINDOW)
            subprocess.run(["reg", "add", "HKCU\\Software\\Microsoft\\GameBar",
                            "/v", "AllowAutoGameMode", "/t", "REG_DWORD", "/d", "1", "/f"],
                           stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL,
                           creationflags=subprocess.CREATE_NO_WINDOW)
            self.log("Game Mode включён.")
            self.game_config["game_mode"] = True
            save_game_config(self.game_config)
        except Exception as e:
            self.log(f"Ошибка: {e}")

    def disable_fullscreen_opt(self):
        self.log("Отключение Fullscreen Optimizations...")
        possible = [
            os.path.join(os.environ.get("PROGRAMFILES", ""), "Epic Games", "Fortnite", "FortniteGame", "Binaries",
                         "Win64", "FortniteClient-Win64-Shipping.exe"),
            os.path.join(os.environ.get("PROGRAMFILES(X86)", ""), "Epic Games", "Fortnite", "FortniteGame", "Binaries",
                         "Win64", "FortniteClient-Win64-Shipping.exe"),
        ]
        found = None
        for p in possible:
            if os.path.exists(p):
                found = p
                break
        if not found:
            self.log("Не удалось найти exe Fortnite.")
            return
        try:
            subprocess.run(["reg", "add",
                            "HKCU\\Software\\Microsoft\\Windows NT\\CurrentVersion\\AppCompatFlags\\Layers",
                            "/v", found, "/t", "REG_SZ", "/d", "~ DISABLEDXMAXIMIZEDWINDOWEDMODE", "/f"],
                           stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL,
                           creationflags=subprocess.CREATE_NO_WINDOW)
            self.log("Fullscreen Optimizations отключены.")
        except Exception as e:
            self.log(f"Ошибка: {e}")

    def set_hags(self, enabled: bool):
        val = "2" if enabled else "1"
        state = "включён" if enabled else "выключен"
        self.log(f"HAGS {state}...")
        try:
            subprocess.run(["reg", "add",
                            "HKLM\\SYSTEM\\CurrentControlSet\\Control\\GraphicsDrivers",
                            "/v", "HwSchMode", "/t", "REG_DWORD", "/d", val, "/f"],
                           stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL,
                           creationflags=subprocess.CREATE_NO_WINDOW)
            self.log(f"HAGS {state}. ТРЕБУЕТСЯ ПЕРЕЗАГРУЗКА.")
            self.status.configure(text="●  Требуется перезагрузка", text_color=COLORS["error"])
            self.game_config["hags"] = bool(enabled)
            save_game_config(self.game_config)
        except Exception as e:
            self.log(f"Ошибка: {e}")

    def clear_cache(self):
        self.log("Очистка кэша...")
        dirs = [os.environ.get("TEMP"),
                os.path.join(os.environ.get("SystemRoot", "C:\\Windows"), "Temp"),
                os.path.join(os.environ.get("LOCALAPPDATA", ""), "FortniteGame", "Saved", "Logs"),
                os.path.join(os.environ.get("LOCALAPPDATA", ""), "D3DSCache")]
        deleted = 0
        for folder in dirs:
            if folder and os.path.exists(folder):
                for name in os.listdir(folder):
                    fp = os.path.join(folder, name)
                    try:
                        if os.path.isfile(fp) or os.path.islink(fp):
                            os.unlink(fp); deleted += 1
                        elif os.path.isdir(fp):
                            shutil.rmtree(fp); deleted += 1
                    except Exception:
                        pass
        self.log(f"Удалено: {deleted} объектов.")

    def kill_processes(self):
        self.log("Закрытие фоновых процессов...")
        procs = ["chrome.exe", "msedge.exe", "opera.exe", "browser.exe",
                 "Discord.exe", "Steam.exe", "Telegram.exe", "Spotify.exe",
                 "OneDrive.exe", "Skype.exe", "YourPhone.exe"]
        killed = 0
        for p in procs:
            if subprocess.run(["taskkill", "/F", "/IM", p],
                              stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL,
                              creationflags=subprocess.CREATE_NO_WINDOW).returncode == 0:
                self.log(f"Закрыт: {p}")
                killed += 1
        self.log(f"Закрыто программ: {killed}." if killed else "Процессы не найдены.")

    def set_high_performance(self):
        self.log("Активация схемы питания...")
        guid = "8c5e7fda-e8bf-4a96-9a85-a6e23a8c635c"
        res = subprocess.run(["powercfg", "/setactive", guid],
                             stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL,
                             creationflags=subprocess.CREATE_NO_WINDOW)
        self.log("Схема изменена." if res.returncode == 0 else "Ошибка: нужны права Админа.")

    def flush_dns(self):
        self.log("Сброс кэша DNS...")
        res = subprocess.run(["ipconfig", "/flushdns"],
                             stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL,
                             creationflags=subprocess.CREATE_NO_WINDOW)
        self.log("Кэш DNS очищен." if res.returncode == 0 else "Не удалось очистить DNS.")

    def disable_game_dvr(self):
        self.log("Отключение Game DVR...")
        try:
            for cmd in [
                ["reg", "add", "HKCU\\System\\GameConfigStore", "/v", "GameDVR_Enabled", "/t", "REG_DWORD", "/d", "0",
                 "/f"],
                ["reg", "add", "HKCU\\System\\GameConfigStore", "/v", "GameDVR_FSEBehaviorMode", "/t", "REG_DWORD",
                 "/d", "2", "/f"],
                ["reg", "add", "HKCU\\Software\\Microsoft\\GameBar", "/v", "AllowAutoGameMode", "/t", "REG_DWORD", "/d",
                 "0", "/f"],
            ]:
                subprocess.run(cmd, stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL,
                               creationflags=subprocess.CREATE_NO_WINDOW)
            self.log("Game DVR отключен.")
        except Exception as e:
            self.log(f"Ошибка: {e}")

    def clear_ram(self):
        self.log("Используйте 'Очистить Standby List' для реальной очистки RAM.")
        self.clear_standby_memory()

    def disable_services(self):
        self.log("Отключение фоновых служб Windows...")
        for srv in ["DiagTrack", "SysMain", "WSearch"]:
            res = subprocess.run(["sc", "config", srv, "start=", "disabled"],
                                 stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL,
                                 creationflags=subprocess.CREATE_NO_WINDOW)
            if res.returncode == 0:
                self.log(f"Служба {srv} отключена.")
            else:
                self.log(f"Не удалось отключить {srv} (нужны права Админа).")

    def clear_clipboard(self):
        self.log("Очистка буфера обмена...")
        try:
            self.root.clipboard_clear()
            self.log("Буфер обмена очищен.")
        except Exception as e:
            self.log(f"Ошибка: {e}")

    def reset_winsock(self):
        self.log("Сброс сетевых протоколов (Winsock)...")
        res = subprocess.run(["netsh", "winsock", "reset"],
                             stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL,
                             creationflags=subprocess.CREATE_NO_WINDOW)
        if res.returncode == 0:
            self.log("Winsock сброшен. Рекомендуется перезагрузить ПК.")
            self.status.configure(text="●  Требуется перезагрузка", text_color=COLORS["success"])
        else:
            self.log("Ошибка сброса Winsock (нужны права Админа).")


if __name__ == "__main__":
    app = FortniteOptimizerApp()
    app.root.mainloop()
