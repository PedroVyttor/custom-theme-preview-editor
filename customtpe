import os
import math
import tkinter as tk
from tkinter import filedialog, colorchooser, messagebox, ttk
from PIL import Image, ImageDraw, ImageFont, ImageTk


class EditorTemaPS4:
    def __init__(self, root):
        self.root = root
        self.root.title("Editor 100% Manipulável - Tema PS4")
        self.root.configure(bg="#18181b")
        self.root.resizable(False, False)

        self.W, self.H = 1280, 720
        self.escala_view = 0.75
        self.view_W = int(self.W * self.escala_view)
        self.view_H = int(self.H * self.escala_view)

        self.img_original = None
        self.img_x = 0
        self.img_y = 0
        self.zoom = 1.0
        self.drag_start_x = 0
        self.drag_start_y = 0

        self.var_usuario = tk.StringVar(value="User1")
        self.var_horario = tk.StringVar(value="00:00")
        self.var_zoom = tk.DoubleVar(value=100.0)
        self.var_pintar_icones = tk.BooleanVar(value=True)
        self.var_pintar_textos = tk.BooleanVar(value=True)
        self.var_remover_fundo_branco = tk.BooleanVar(value=False)
        self.var_mostrar_guias = tk.BooleanVar(value=False)

        self.cor_solida = "#FFFFFF"
        self.var_r = tk.IntVar(value=255)
        self.var_g = tk.IntVar(value=255)
        self.var_b = tk.IntVar(value=255)
        self.var_hex = tk.StringVar(value="#FFFFFF")
        self._atualizando_cor = False
        self.slots_icones = {
            "Topo - PS Plus": {
                "cx": 42, "cy": 38, "w": 30, "h": 30, "escala": 1.0, "img": None,
                "keywords": ["plus", "psplus", "ps_plus"]
            },
            "Topo - Notificações": {
                "cx": 115, "cy": 38, "w": 28, "h": 28, "escala": 1.0, "img": None,
                "keywords": ["notif", "notificacao", "notificacoes", "notification", "alert", "info"]
            },
            "Topo - Amigos": {
                "cx": 525, "cy": 38, "w": 32, "h": 28, "escala": 1.0, "img": None,
                "keywords": ["friend", "amigos", "msg", "mensagens", "message", "party"]
            },
            "Topo - Perfil": {
                "cx": 585, "cy": 38, "w": 28, "h": 28, "escala": 1.0, "img": None,
                "keywords": ["profile", "perfil", "user", "usuario", "avatar"]
            },
            "Topo - Troféus": {
                "cx": 925, "cy": 38, "w": 28, "h": 28, "escala": 1.0, "img": None,
                "keywords": ["trophy", "trophies", "trofeu", "trofeus", "bag", "maleta"]
            },
            "Menu - PlayStation Store": {
                "cx": 88, "cy": 168, "w": 68, "h": 68, "escala": 1.0, "img": None,
                "keywords": ["store", "psstore", "loja", "sacola"]
            },
            "Menu - What's New (Destaque)": {
                "cx": 285, "cy": 235, "w": 165, "h": 165, "escala": 1.0, "img": None,
                "keywords": ["whatsnew", "whats_new", "novidades", "destaque", "main"]
            },
            "Menu - Navegador (WWW)": {
                "cx": 495, "cy": 215, "w": 115, "h": 115, "escala": 1.0, "img": None,
                "keywords": ["www", "browser", "navegador", "internet", "web"]
            },
            "Menu - Disco / Jogo": {
                "cx": 665, "cy": 215, "w": 115, "h": 115, "escala": 1.0, "img": None,
                "keywords": ["disc", "disco", "cd", "dvd", "game", "jogo"]
            },
            "Menu - Galeria de Capturas": {
                "cx": 825, "cy": 215, "w": 115, "h": 115, "escala": 1.0, "img": None,
                "keywords": ["gallery", "galeria", "capture", "capturas", "photo", "media"]
            },
            "Menu - Biblioteca": {
                "cx": 985, "cy": 215, "w": 115, "h": 115, "escala": 1.0, "img": None,
                "keywords": ["library", "biblioteca", "estante", "shelf"]
            },
            "Menu - PS App / Controle": {
                "cx": 1155, "cy": 215, "w": 135, "h": 135, "escala": 1.0, "img": None,
                "keywords": ["psapp", "app", "controle", "controller", "remote", "link"]
            },
            "Menu - Música (Borda Direita)": {
                "cx": 1272, "cy": 215, "w": 95, "h": 95, "escala": 1.0, "img": None,
                "keywords": ["music", "musica", "spotify", "audio", "som"]
            },
        }

        self.var_slot_selecionado = tk.StringVar(value="Menu - What's New (Destaque)")
        self.var_escala_icone = tk.DoubleVar(value=100.0)
        self.var_escala_todos = tk.DoubleVar(value=100.0)
        self.var_pos_x_icone = tk.IntVar(value=285)
        self.var_pos_y_icone = tk.IntVar(value=235)
        self.var_modo_arrasto = tk.StringVar(value="wallpaper")

        self.criar_interface()
        self.carregar_pasta_automatica_inicial()
        self.atualizar_preview()

    def criar_interface(self):
        bar1 = tk.Frame(self.root, bg="#27272a", pady=7, padx=12)
        bar1.pack(fill=tk.X)

        tk.Button(
            bar1, text="📂 Wallpaper", command=self.carregar_wallpaper,
            bg="#2563eb", fg="white", font=("Segoe UI", 9, "bold"),
            relief=tk.FLAT, padx=10, pady=4, cursor="hand2"
        ).pack(side=tk.LEFT, padx=(0, 8))

        tk.Button(
            bar1, text="📁 Carregar Pasta de Ícones", command=self.selecionar_pasta_icones,
            bg="#0d9488", fg="white", font=("Segoe UI", 9, "bold"),
            relief=tk.FLAT, padx=10, pady=4, cursor="hand2"
        ).pack(side=tk.LEFT, padx=(0, 12))

        tk.Label(bar1, text="Zoom Fundo:", bg="#27272a", fg="#e4e4e7", font=("Segoe UI", 9)).pack(side=tk.LEFT)
        tk.Scale(
            bar1, from_=10, to=300, orient=tk.HORIZONTAL, variable=self.var_zoom,
            command=self.ao_mudar_zoom, bg="#27272a", fg="white", highlightthickness=0,
            troughcolor="#3f3f46", length=95, showvalue=False
        ).pack(side=tk.LEFT, padx=3)

        tk.Button(
            bar1, text="🎯 Ajustar", command=self.ajustar_a_tela,
            bg="#3f3f46", fg="white", font=("Segoe UI", 8),
            relief=tk.FLAT, padx=7, pady=3, cursor="hand2"
        ).pack(side=tk.LEFT, padx=(2, 10))

        tk.Label(bar1, text="Usuário:", bg="#27272a", fg="#e4e4e7", font=("Segoe UI", 9)).pack(side=tk.LEFT)
        e_user = tk.Entry(bar1, textvariable=self.var_usuario, width=9, bg="#3f3f46", fg="white", insertbackground="white", relief=tk.FLAT)
        e_user.pack(side=tk.LEFT, padx=(4, 8), ipady=2)
        e_user.bind("<KeyRelease>", lambda e: self.atualizar_preview())

        tk.Label(bar1, text="Hora:", bg="#27272a", fg="#e4e4e7", font=("Segoe UI", 9)).pack(side=tk.LEFT)
        e_hora = tk.Entry(bar1, textvariable=self.var_horario, width=5, bg="#3f3f46", fg="white", insertbackground="white", relief=tk.FLAT)
        e_hora.pack(side=tk.LEFT, padx=(4, 10), ipady=2)
        e_hora.bind("<KeyRelease>", lambda e: self.atualizar_preview())

        tk.Button(
            bar1, text="💾 Salvar Imagem", command=self.salvar_imagem,
            bg="#16a34a", fg="white", font=("Segoe UI", 9, "bold"),
            relief=tk.FLAT, padx=12, pady=4, cursor="hand2"
        ).pack(side=tk.RIGHT)

        bar2 = tk.Frame(self.root, bg="#202024", pady=7, padx=12)
        bar2.pack(fill=tk.X)

        tk.Label(bar2, text="Ícone:", bg="#202024", fg="#e4e4e7", font=("Segoe UI", 9, "bold")).pack(side=tk.LEFT)

        combo_slots = ttk.Combobox(
            bar2, textvariable=self.var_slot_selecionado,
            values=list(self.slots_icones.keys()), state="readonly", width=25
        )
        combo_slots.pack(side=tk.LEFT, padx=(5, 5))
        combo_slots.bind("<<ComboboxSelected>>", self.ao_selecionar_slot)

        tk.Button(
            bar2, text="🖼️ Trocar", command=self.substituir_icone_atual,
            bg="#4f46e5", fg="white", font=("Segoe UI", 9, "bold"),
            relief=tk.FLAT, padx=8, pady=3, cursor="hand2"
        ).pack(side=tk.LEFT, padx=2)

        tk.Button(
            bar2, text="↺ Reset", command=self.restaurar_icone_atual,
            bg="#3f3f46", fg="white", font=("Segoe UI", 8),
            relief=tk.FLAT, padx=6, pady=3, cursor="hand2"
        ).pack(side=tk.LEFT, padx=(2, 10))

        tk.Label(bar2, text="Tam. Ícone:", bg="#202024", fg="#e4e4e7", font=("Segoe UI", 9)).pack(side=tk.LEFT)
        tk.Scale(
            bar2, from_=20, to=250, orient=tk.HORIZONTAL, variable=self.var_escala_icone,
            command=self.ao_mudar_escala_icone, bg="#202024", fg="white", highlightthickness=0,
            troughcolor="#3f3f46", length=95, showvalue=False
        ).pack(side=tk.LEFT, padx=3)

        # Tamanho global de todos os ícones
        tk.Label(bar2, text="Tam. Todos:", bg="#202024", fg="#e4e4e7", font=("Segoe UI", 9)).pack(side=tk.LEFT, padx=(6, 0))
        tk.Scale(
            bar2, from_=30, to=200, orient=tk.HORIZONTAL, variable=self.var_escala_todos,
            command=self.ao_mudar_escala_todos, bg="#202024", fg="white", highlightthickness=0,
            troughcolor="#3f3f46", length=85, showvalue=False
        ).pack(side=tk.LEFT, padx=3)

        tk.Label(bar2, text="X:", bg="#202024", fg="#a1a1aa", font=("Segoe UI", 8)).pack(side=tk.LEFT, padx=(6, 1))
        sb_x = tk.Spinbox(bar2, from_=0, to=1280, textvariable=self.var_pos_x_icone, width=4, command=self.ao_mudar_xy_icone, bg="#3f3f46", fg="white", relief=tk.FLAT)
        sb_x.pack(side=tk.LEFT)
        sb_x.bind("<KeyRelease>", lambda e: self.ao_mudar_xy_icone())

        tk.Label(bar2, text="Y:", bg="#202024", fg="#a1a1aa", font=("Segoe UI", 8)).pack(side=tk.LEFT, padx=(4, 1))
        sb_y = tk.Spinbox(bar2, from_=0, to=720, textvariable=self.var_pos_y_icone, width=4, command=self.ao_mudar_xy_icone, bg="#3f3f46", fg="white", relief=tk.FLAT)
        sb_y.pack(side=tk.LEFT)
        sb_y.bind("<KeyRelease>", lambda e: self.ao_mudar_xy_icone())

        tk.Checkbutton(
            bar2, text="Guias", variable=self.var_mostrar_guias,
            command=self.atualizar_preview, bg="#202024", fg="#a1a1aa",
            selectcolor="#3f3f46", activebackground="#202024", activeforeground="white",
            font=("Segoe UI", 8)
        ).pack(side=tk.RIGHT)

        bar3 = tk.Frame(self.root, bg="#1c1c20", pady=6, padx=12)
        bar3.pack(fill=tk.X)

        self.btn_cor = tk.Button(
            bar3, text="🎨 Paleta", command=self.escolher_cor_solida,
            bg=self.cor_solida, fg="#000000", font=("Segoe UI", 9, "bold"),
            relief=tk.FLAT, padx=8, pady=2, cursor="hand2"
        )
        self.btn_cor.pack(side=tk.LEFT, padx=(0, 8))

        for canal, var, cor_trough in [("R", self.var_r, "#7f1d1d"), ("G", self.var_g, "#14532d"), ("B", self.var_b, "#1e3a8a")]:
            tk.Label(bar3, text=canal, bg="#1c1c20", fg="#e4e4e7", font=("Segoe UI", 8, "bold")).pack(side=tk.LEFT)
            tk.Scale(
                bar3, from_=0, to=255, orient=tk.HORIZONTAL, variable=var,
                command=self.ao_mudar_rgb_tempo_real, bg="#1c1c20", fg="white",
                highlightthickness=0, troughcolor=cor_trough, length=75, showvalue=False
            ).pack(side=tk.LEFT, padx=(2, 6))

        tk.Label(bar3, text="HEX:", bg="#1c1c20", fg="#a1a1aa", font=("Segoe UI", 8)).pack(side=tk.LEFT, padx=(2, 2))
        e_hex = tk.Entry(bar3, textvariable=self.var_hex, width=8, bg="#3f3f46", fg="white", insertbackground="white", relief=tk.FLAT)
        e_hex.pack(side=tk.LEFT, padx=(0, 10), ipady=2)
        e_hex.bind("<KeyRelease>", self.ao_digitar_hex)

        tk.Checkbutton(
            bar3, text="Pintar Ícones", variable=self.var_pintar_icones,
            command=self.atualizar_preview, bg="#1c1c20", fg="#e4e4e7",
            selectcolor="#3f3f46", activebackground="#1c1c20", activeforeground="white",
            font=("Segoe UI", 9)
        ).pack(side=tk.LEFT, padx=3)

        tk.Checkbutton(
            bar3, text="Pintar Textos/Caixa", variable=self.var_pintar_textos,
            command=self.atualizar_preview, bg="#1c1c20", fg="#e4e4e7",
            selectcolor="#3f3f46", activebackground="#1c1c20", activeforeground="white",
            font=("Segoe UI", 9)
        ).pack(side=tk.LEFT, padx=3)

        tk.Checkbutton(
            bar3, text="Remover Fundo Branco", variable=self.var_remover_fundo_branco,
            command=self.atualizar_preview, bg="#1c1c20", fg="#a1a1aa",
            selectcolor="#3f3f46", activebackground="#1c1c20", activeforeground="white",
            font=("Segoe UI", 8)
        ).pack(side=tk.RIGHT)

        self.canvas = tk.Canvas(
            self.root, width=self.view_W, height=self.view_H,
            bg="#09090b", highlightthickness=0, cursor="fleur"
        )
        self.canvas.pack(padx=12, pady=10)

        self.canvas.bind("<ButtonPress-1>", self.iniciar_arrasto)
        self.canvas.bind("<B1-Motion>", self.arrastar_elemento)
        self.canvas.bind("<MouseWheel>", self.zoom_scroll)

        tk.Label(
            self.root,
            text="Clique e arraste um ícone para movê-lo • Clique fora dos ícones para arrastar o wallpaper • Rodinha do mouse: zoom no wallpaper (ou segure Ctrl para redimensionar o ícone)",
            bg="#18181b", fg="#a1a1aa", font=("Segoe UI", 8), pady=4
        ).pack()

    def hex_para_rgb(self, hex_cor):
        hex_cor = hex_cor.lstrip("#")
        if len(hex_cor) != 6:
            return (255, 255, 255)
        try:
            return tuple(int(hex_cor[i:i+2], 16) for i in (0, 2, 4))
        except ValueError:
            return (255, 255, 255)

    def aplicar_nova_cor(self, hex_cor, atualizar_sliders=True, atualizar_hex=True):
        if self._atualizando_cor:
            return
        self._atualizando_cor = True
        self.cor_solida = hex_cor.upper()
        r, g, b = self.hex_para_rgb(self.cor_solida)

        if atualizar_sliders:
            self.var_r.set(r)
            self.var_g.set(g)
            self.var_b.set(b)
        if atualizar_hex:
            self.var_hex.set(self.cor_solida)

        luminancia = (0.299 * r + 0.587 * g + 0.114 * b)
        texto_cor = "#000000" if luminancia > 140 else "#FFFFFF"
        self.btn_cor.configure(bg=self.cor_solida, fg=texto_cor)
        self._atualizando_cor = False
        self.atualizar_preview()

    def ao_mudar_rgb_tempo_real(self, _=None):
        if self._atualizando_cor:
            return
        hex_cor = f"#{self.var_r.get():02X}{self.var_g.get():02X}{self.var_b.get():02X}"
        self.aplicar_nova_cor(hex_cor, atualizar_sliders=False, atualizar_hex=True)

    def ao_digitar_hex(self, _=None):
        val = self.var_hex.get().strip()
        if not val.startswith("#"):
            val = "#" + val
        if len(val) == 7:
            try:
                int(val[1:], 16)
                self.aplicar_nova_cor(val, atualizar_sliders=True, atualizar_hex=False)
            except ValueError:
                pass

    def escolher_cor_solida(self):
        cor = colorchooser.askcolor(title="Escolha a cor sólida dos ícones", initialcolor=self.cor_solida)
        if cor and cor[1]:
            self.aplicar_nova_cor(cor[1], atualizar_sliders=True, atualizar_hex=True)

    def carregar_pasta_automatica_inicial(self):
        pasta_padrao = os.path.join(os.path.dirname(os.path.abspath(__file__)), "ICONS")
        if os.path.isdir(pasta_padrao):
            self.importar_icones_da_pasta(pasta_padrao, silenciar=True)

    def selecionar_pasta_icones(self):
        pasta = filedialog.askdirectory(title="Selecione a pasta contendo os ícones (PNG/JPG)")
        if pasta:
            self.importar_icones_da_pasta(pasta, silenciar=False)

    def importar_icones_da_pasta(self, pasta, silenciar=False):
        arquivos = [
            f for f in os.listdir(pasta)
            if f.lower().endswith((".png", ".jpg", ".jpeg", ".webp", ".bmp"))
        ]
        arquivos.sort()
        carregados = 0
        usados = set()
        
        for slot_nome, dados in self.slots_icones.items():
            for arq in arquivos:
                if arq in usados:
                    continue
                nome_limpo = os.path.splitext(arq)[0].lower()
                if any(kw in nome_limpo for kw in dados["keywords"]):
                    caminho = os.path.join(pasta, arq)
                    dados["img"] = Image.open(caminho).convert("RGBA")
                    usados.add(arq)
                    carregados += 1
                    break

        restantes = [a for a in arquivos if a not in usados]
        if restantes:
            for slot_nome, dados in self.slots_icones.items():
                if dados["img"] is None and restantes:
                    arq = restantes.pop(0)
                    caminho = os.path.join(pasta, arq)
                    dados["img"] = Image.open(caminho).convert("RGBA")
                    carregados += 1

        self.atualizar_preview()
        if not silenciar:
            messagebox.showinfo(
                "Pasta Carregada",
                f"{carregados} ícone(s) aplicado(s) automaticamente a partir da pasta selecionada!"
            )

    def ao_selecionar_slot(self, _=None):
        slot = self.var_slot_selecionado.get()
        dados = self.slots_icones[slot]
        self.var_escala_icone.set(round(dados["escala"] * 100))
        self.var_pos_x_icone.set(dados["cx"])
        self.var_pos_y_icone.set(dados["cy"])
        self.atualizar_preview()

    def ao_mudar_escala_icone(self, val):
        slot = self.var_slot_selecionado.get()
        self.slots_icones[slot]["escala"] = float(val) / 100.0
        self.atualizar_preview()

    def ao_mudar_escala_todos(self, val):
        fator = float(val) / 100.0
        for dados in self.slots_icones.values():
            dados["escala"] = fator
        self.var_escala_icone.set(round(fator * 100))
        self.atualizar_preview()

    def ao_mudar_xy_icone(self):
        try:
            slot = self.var_slot_selecionado.get()
            self.slots_icones[slot]["cx"] = int(self.var_pos_x_icone.get())
            self.slots_icones[slot]["cy"] = int(self.var_pos_y_icone.get())
            self.atualizar_preview()
        except (ValueError, tk.TclError):
            pass

    def substituir_icone_atual(self):
        slot = self.var_slot_selecionado.get()
        caminho = filedialog.askopenfilename(
            title=f"Selecionar imagem para: {slot}",
            filetypes=[("Imagens", "*.png;*.jpg;*.jpeg;*.webp;*.bmp")]
        )
        if caminho:
            self.slots_icones[slot]["img"] = Image.open(caminho).convert("RGBA")
            self.atualizar_preview()

    def restaurar_icone_atual(self):
        slot = self.var_slot_selecionado.get()
        dados = self.slots_icones[slot]
        dados["img"] = None
        dados["escala"] = 1.0
        self.var_escala_icone.set(100)
        self.atualizar_preview()

    def carregar_wallpaper(self):
        caminho = filedialog.askopenfilename(
            title="Selecione o papel de parede",
            filetypes=[("Imagens", "*.jpg;*.jpeg;*.png;*.webp;*.bmp")]
        )
        if caminho:
            self.img_original = Image.open(caminho).convert("RGBA")
            self.ajustar_a_tela()

    def ajustar_a_tela(self):
        if not self.img_original:
            return
        escala_w = self.W / self.img_original.width
        escala_h = self.H / self.img_original.height
        self.zoom = max(escala_w, escala_h)
        self.var_zoom.set(round(self.zoom * 100))

        nova_w = int(self.img_original.width * self.zoom)
        nova_h = int(self.img_original.height * self.zoom)
        self.img_x = (self.W - nova_w) // 2
        self.img_y = (self.H - nova_h) // 2
        self.atualizar_preview()

    def ao_mudar_zoom(self, val):
        if not self.img_original:
            return
        novo_zoom = float(val) / 100.0
        centro_x = self.img_x + (self.img_original.width * self.zoom) / 2
        centro_y = self.img_y + (self.img_original.height * self.zoom) / 2

        self.zoom = novo_zoom
        self.img_x = int(centro_x - (self.img_original.width * self.zoom) / 2)
        self.img_y = int(centro_y - (self.img_original.height * self.zoom) / 2)
        self.atualizar_preview()

    def zoom_scroll(self, event):
        if event.state & 0x0004:
            slot = self.var_slot_selecionado.get()
            fator = 1.06 if event.delta > 0 else 0.94
            nova_esc = max(0.2, min(2.5, self.slots_icones[slot]["escala"] * fator))
            self.slots_icones[slot]["escala"] = nova_esc
            self.var_escala_icone.set(round(nova_esc * 100))
            self.atualizar_preview()
            return

        if not self.img_original:
            return
        fator = 1.05 if event.delta > 0 else 0.95
        novo_zoom_pct = max(10, min(300, self.var_zoom.get() * fator))
        self.var_zoom.set(novo_zoom_pct)
        self.ao_mudar_zoom(novo_zoom_pct)

    def iniciar_arrasto(self, event):
        self.drag_start_x = event.x
        self.drag_start_y = event.y

        real_x = event.x / self.escala_view
        real_y = event.y / self.escala_view

        self.var_modo_arrasto.set("wallpaper")
        for slot_nome, dados in reversed(list(self.slots_icones.items())):
            half_w = (dados["w"] * dados["escala"]) / 2 + 8
            half_h = (dados["h"] * dados["escala"]) / 2 + 8
            if abs(real_x - dados["cx"]) <= half_w and abs(real_y - dados["cy"]) <= half_h:
                self.var_slot_selecionado.set(slot_nome)
                self.ao_selecionar_slot()
                self.var_modo_arrasto.set("icone")
                break

    def arrastar_elemento(self, event):
        dx = (event.x - self.drag_start_x) / self.escala_view
        dy = (event.y - self.drag_start_y) / self.escala_view
        self.drag_start_x = event.x
        self.drag_start_y = event.y

        if self.var_modo_arrasto.get() == "icone":
            slot = self.var_slot_selecionado.get()
            dados = self.slots_icones[slot]
            dados["cx"] = int(max(0, min(self.W, dados["cx"] + dx)))
            dados["cy"] = int(max(0, min(self.H, dados["cy"] + dy)))
            self.var_pos_x_icone.set(dados["cx"])
            self.var_pos_y_icone.set(dados["cy"])
            self.atualizar_preview()
        elif self.img_original:
            self.img_x += int(dx)
            self.img_y += int(dy)
            self.atualizar_preview()

    def processar_imagem_icone(self, img_rgba, max_w, max_h):
        img = img_rgba.copy()

        if self.var_remover_fundo_branco.get():
            pixels = img.getdata()
            novos_pixels = []
            for r, g, b, a in pixels:
                if r > 235 and g > 235 and b > 235:
                    novos_pixels.append((r, g, b, 0))
                else:
                    novos_pixels.append((r, g, b, a))
            img.putdata(novos_pixels)

        ratio = min(max_w / img.width, max_h / img.height)
        novo_w = max(1, int(img.width * ratio))
        novo_h = max(1, int(img.height * ratio))
        img = img.resize((novo_w, novo_h), Image.Resampling.LANCZOS)

        if self.var_pintar_icones.get():
            r, g, b = self.hex_para_rgb(self.cor_solida)
            alfa = img.getchannel("A")
            camada_cor = Image.new("RGBA", img.size, (r, g, b, 255))
            camada_cor.putalpha(alfa)
            img = camada_cor

        return img

    def desenhar_icone_padrao(self, ui_layer, slot_nome, dados, cor_principal):
        temp = Image.new("RGBA", (self.W, self.H), (0, 0, 0, 0))
        draw = ImageDraw.Draw(temp)

        r_sol, g_sol, b_sol = self.hex_para_rgb(self.cor_solida)
        cor_solida_rgba = (r_sol, g_sol, b_sol, 255)
        pintar = self.var_pintar_icones.get()

        if slot_nome == "Topo - PS Plus":
            cor = cor_solida_rgba if pintar else (243, 198, 35, 255)
            draw.rectangle([38, 25, 46, 51], fill=cor)
            draw.rectangle([29, 34, 55, 42], fill=cor)
            orig_cx, orig_cy = 42, 38

        elif slot_nome == "Topo - Notificações":
            draw.ellipse([102, 26, 128, 48], fill=cor_principal)
            draw.polygon([(108, 46), (104, 54), (115, 49)], fill=cor_principal)
            draw.rectangle([113, 34, 117, 44], fill=(30, 30, 30, 255))
            draw.ellipse([113, 29, 117, 32], fill=(30, 30, 30, 255))
            orig_cx, orig_cy = 115, 38

        elif slot_nome == "Topo - Amigos":
            draw.rectangle([510, 27, 532, 42], outline=cor_principal, width=2)
            draw.rectangle([518, 34, 540, 49], fill=(40, 40, 40, 180), outline=cor_principal, width=2)
            orig_cx, orig_cy = 525, 38

        elif slot_nome == "Topo - Perfil":
            draw.polygon([(585, 26), (571, 38), (599, 38)], fill=cor_principal)
            draw.rectangle([575, 38, 595, 50], fill=cor_principal)
            draw.ellipse([581, 32, 589, 40], fill=(50, 50, 50, 255))
            orig_cx, orig_cy = 585, 38

        elif slot_nome == "Topo - Troféus":
            draw.rectangle([912, 32, 938, 49], fill=cor_principal)
            draw.rectangle([919, 27, 931, 32], outline=cor_principal, width=2)
            orig_cx, orig_cy = 925, 38

        elif slot_nome == "Menu - PlayStation Store":
            cor_sacola = cor_solida_rgba if pintar else (30, 115, 210, 255)
            cor_detalhe = (30, 30, 30, 255) if pintar else (255, 255, 255, 245)
            draw.rectangle([60, 142, 116, 202], fill=cor_sacola)
            draw.arc([74, 126, 102, 152], 180, 360, fill=cor_sacola if pintar else cor_detalhe, width=3)
            draw.rectangle([71, 158, 82, 169], outline=cor_detalhe, width=2)
            draw.polygon([(98, 158), (92, 169), (104, 169)], outline=cor_detalhe, width=2)
            draw.line([(71, 178), (82, 189)], fill=cor_detalhe, width=2)
            draw.line([(82, 178), (71, 189)], fill=cor_detalhe, width=2)
            draw.ellipse([92, 178, 104, 189], outline=cor_detalhe, width=2)
            orig_cx, orig_cy = 88, 168

        elif slot_nome == "Menu - What's New (Destaque)":
            draw.rectangle([222, 160, 272, 210], outline=cor_principal, width=6)
            draw.polygon([(325, 160), (295, 212), (355, 212)], outline=cor_principal, width=6)
            draw.line([(222, 242), (272, 292)], fill=cor_principal, width=7)
            draw.line([(272, 242), (222, 292)], fill=cor_principal, width=7)
            draw.ellipse([298, 242, 352, 296], outline=cor_principal, width=6)
            orig_cx, orig_cy = 285, 235

        elif slot_nome == "Menu - Navegador (WWW)":
            cx, cy, r = 495, 215, 52
            for angle in range(0, 360, 20):
                rad = math.radians(angle)
                px = cx + r * math.cos(rad)
                py = cy + r * math.sin(rad)
                draw.ellipse([px - 4, py - 4, px + 4, py + 4], fill=cor_principal)
            try:
                f_www = ImageFont.truetype("arialbd.ttf", 26)
            except IOError:
                f_www = ImageFont.load_default()
            draw.text((458, 200), "WWW", font=f_www, fill=cor_principal)
            orig_cx, orig_cy = 495, 215

        elif slot_nome == "Menu - Disco / Jogo":
            draw.ellipse([613, 163, 717, 267], fill=cor_principal)
            draw.ellipse([651, 201, 679, 229], fill=(40, 40, 40, 210))
            orig_cx, orig_cy = 665, 215

        elif slot_nome == "Menu - Galeria de Capturas":
            draw.rectangle([773, 175, 865, 250], outline=cor_principal, width=5)
            draw.polygon([(782, 242), (808, 206), (828, 242)], fill=cor_principal)
            draw.polygon([(812, 242), (836, 214), (856, 242)], fill=cor_principal)
            draw.ellipse([835, 188, 851, 204], fill=cor_principal)
            draw.rectangle([830, 160, 882, 205], fill=(30, 30, 30, 220), outline=cor_principal, width=4)
            orig_cx, orig_cy = 825, 215

        elif slot_nome == "Menu - Biblioteca":
            draw.rectangle([932, 163, 1038, 267], outline=cor_principal, width=5)
            draw.line([(932, 215), (1038, 215)], fill=cor_principal, width=5)
            for x_book in range(948, 1025, 14):
                draw.line([(x_book, 173), (x_book, 207)], fill=cor_principal, width=4)
                draw.line([(x_book, 223), (x_book, 257)], fill=cor_principal, width=4)
            orig_cx, orig_cy = 985, 215

        elif slot_nome == "Menu - PS App / Controle":
            cor_bloco = cor_solida_rgba if pintar else (38, 178, 76, 255)
            cor_grade = (30, 30, 30, 255) if pintar else (255, 255, 255, 245)
            draw.rectangle([1088, 148, 1222, 282], fill=cor_bloco)
            for row in range(3):
                for col in range(3):
                    gx = 1106 + col * 36
                    gy = 166 + row * 36
                    draw.rectangle([gx, gy, gx + 26, gy + 26], fill=cor_grade)
            draw.ellipse([1172, 232, 1216, 276], fill=cor_grade, outline=cor_bloco, width=4)
            draw.ellipse([1182, 248, 1190, 256], fill=cor_bloco)
            draw.ellipse([1198, 248, 1206, 256], fill=cor_bloco)
            orig_cx, orig_cy = 1155, 215

        elif slot_nome == "Menu - Música (Borda Direita)":
            draw.ellipse([1256, 232, 1280, 256], fill=cor_principal)
            draw.rectangle([1272, 178, 1280, 244], fill=cor_principal)
            orig_cx, orig_cy = 1272, 215
        else:
            return

        bbox = temp.getbbox()
        if not bbox:
            return
        crop = temp.crop(bbox)
        escala = dados["escala"]
        if escala != 1.0:
            nw = max(1, int(crop.width * escala))
            nh = max(1, int(crop.height * escala))
            crop = crop.resize((nw, nh), Image.Resampling.LANCZOS)

        offset_x = (bbox[0] - orig_cx) * escala
        offset_y = (bbox[1] - orig_cy) * escala
        paste_x = int(dados["cx"] + offset_x)
        paste_y = int(dados["cy"] + offset_y)
        ui_layer.paste(crop, (paste_x, paste_y), crop)

    def gerar_camada_ui(self):
        ui = Image.new("RGBA", (self.W, self.H), (0, 0, 0, 0))
        draw = ImageDraw.Draw(ui)

        for y in range(85):
            alpha = int(115 * (1 - y / 85))
            draw.line([(0, y), (self.W, y)], fill=(0, 0, 0, alpha))

        try:
            font_whats_new = ImageFont.truetype("arial.ttf", 34)
            font_top = ImageFont.truetype("arial.ttf", 18)
            font_small = ImageFont.truetype("arial.ttf", 11)
        except IOError:
            font_whats_new = font_top = font_small = ImageFont.load_default()

        branco = (255, 255, 255, 245)
        r_sol, g_sol, b_sol = self.hex_para_rgb(self.cor_solida)
        cor_solida_rgba = (r_sol, g_sol, b_sol, 255)

        cor_icones = cor_solida_rgba if self.var_pintar_icones.get() else branco
        cor_textos = cor_solida_rgba if self.var_pintar_textos.get() else branco

        draw.text((606, 28), self.var_usuario.get(), font=font_top, fill=cor_textos)
        draw.text((1185, 28), self.var_horario.get(), font=font_top, fill=cor_textos)
        draw.text((48, 212), "PlayStation Store", font=font_small, fill=cor_textos)
        draw.rectangle([160, 105, 410, 410], outline=cor_textos, width=4)
        draw.text((425, 365), "What's New", font=font_whats_new, fill=cor_textos)

        for slot_nome, dados in self.slots_icones.items():
            if dados["img"] is not None:
                alvo_w = max(8, int(dados["w"] * dados["escala"]))
                alvo_h = max(8, int(dados["h"] * dados["escala"]))
                icone_proc = self.processar_imagem_icone(dados["img"], alvo_w, alvo_h)
                pos_x = int(dados["cx"] - icone_proc.width // 2)
                pos_y = int(dados["cy"] - icone_proc.height // 2)
                ui.paste(icone_proc, (pos_x, pos_y), icone_proc)
            else:
                self.desenhar_icone_padrao(ui, slot_nome, dados, cor_icones)

        return ui

    def compor_imagem_final(self, alta_qualidade=False, incluir_guias=False):
        base = Image.new("RGBA", (self.W, self.H), (120, 20, 25, 255))

        if self.img_original:
            nova_w = max(1, int(self.img_original.width * self.zoom))
            nova_h = max(1, int(self.img_original.height * self.zoom))
            metodo = Image.Resampling.LANCZOS if alta_qualidade else Image.Resampling.BILINEAR
            img_redim = self.img_original.resize((nova_w, nova_h), metodo)
            base.paste(img_redim, (self.img_x, self.img_y), img_redim)

        ui = self.gerar_camada_ui()
        comp = Image.alpha_composite(base, ui)

        if incluir_guias and self.var_mostrar_guias.get():
            draw = ImageDraw.Draw(comp)
            slot_sel = self.var_slot_selecionado.get()
            for nome, dados in self.slots_icones.items():
                hw = (dados["w"] * dados["escala"]) / 2
                hh = (dados["h"] * dados["escala"]) / 2
                cor_guia = (56, 189, 248, 255) if nome == slot_sel else (255, 255, 255, 110)
                larg = 2 if nome == slot_sel else 1
                draw.rectangle(
                    [dados["cx"] - hw, dados["cy"] - hh, dados["cx"] + hw, dados["cy"] + hh],
                    outline=cor_guia, width=larg
                )

        return comp

    def atualizar_preview(self):
        img_completa = self.compor_imagem_final(alta_qualidade=False, incluir_guias=True)
        img_preview = img_completa.resize((self.view_W, self.view_H), Image.Resampling.BILINEAR)
        self.tk_img = ImageTk.PhotoImage(img_preview)
        self.canvas.delete("all")
        self.canvas.create_image(0, 0, anchor=tk.NW, image=self.tk_img)

    def salvar_imagem(self):
        caminho = filedialog.asksaveasfilename(
            title="Salvar Preview do Tema PS4",
            defaultextension=".png",
            initialfile="preview_tema_ps4.png",
            filetypes=[("PNG", "*.png"), ("JPEG", "*.jpg")]
        )
        if caminho:
            final = self.compor_imagem_final(alta_qualidade=True, incluir_guias=False)
            final.convert("RGB").save(caminho, quality=95)
            messagebox.showinfo("Salvo!", "Preview do tema salvo com sucesso!")


if __name__ == "__main__":
    root = tk.Tk()
    app = EditorTemaPS4(root)
    root.mainloop()
