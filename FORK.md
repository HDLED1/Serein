# Serein GL2 — fork com interface leve para GPUs antigas (OpenGL 2.1)

Fork do [Serein](https://github.com/ViceVerse-cz/Serein) (cliente Discord nativo em Rust)
cujo **renderizador padrão é o backend `glow` do eframe, que desenha com OpenGL 2.1 puro
(GLES 2.0 em mobile)**. O upstream usa `wgpu`, que exige Vulkan, DirectX 12, Metal ou
OpenGL 3.3+ — em GPUs com driver limitado a OpenGL 2.1 (Intel GMA/HD antigos, Radeon
R300–R600, GeForce 7000–9000 etc.) o cliente não abre. Este fork abre.

A interface **não mudou visualmente**: mesmos widgets, temas, efeitos e recursos. Só o
renderizador (e o modo de compatibilidade) mudou.

## O que mudou

| Área | Antes (upstream) | Agora (fork GL2) |
| --- | --- | --- |
| Renderizador padrão | `eframe::Renderer::Wgpu` | `eframe::Renderer::Glow` (OpenGL 2.1) |
| Opção de software | WARP/`WGPU_BACKEND=gl` (ainda precisa de GL 3.3 no wgpu) | Flag `--software`: reinicia com Mesa llvmpipe (`LIBGL_ALWAYS_SOFTWARE=1`, `GALLIUM_DRIVER=llvmpipe`) |
| Conversão de vídeo | NV12/I420 → RGBA na GPU (WGSL) | No glow cai automaticamente no **fallback de CPU** que já existia (`Picture::to_rgba` → textura egui comum); na GPU o pipeline WGSL continua (modo wgpu) |
| Adaptador de vídeo nas Configurações | Nome do adapter wgpu | String do driver OpenGL via novo `eframe::glow_driver()` (ex.: `Mesa Intel(R) HD Graphics (2.1 Mesa ...)`) |
| Intel GL no Windows (bug #965/#1126 de offset na title bar) | Detectado pelo adapter wgpu | Detectado pela string do driver; a mesma regra usa a title bar nativa |
| API gráfica no banco de preferências | `automatic` | `glow` é o novo default de primeira instalação; valores já salvos (ex.: `automatic`) são preservados |

### Arquivos alterados

- `Cargo.toml` — feature `glow` habilitada no `eframe` (ao lado de `wgpu`, que continua
  disponível para quem tiver GPU moderna).
- `crates/model/src/graphics.rs` — nova variante `GraphicsApi::Glow` (rótulo "OpenGL 2.1"),
  primeira na lista `ALL`.
- `crates/local-store/src/lib.rs` — preferência de primeira instalação = `glow`; teste de
  linhas legadas atualizado.
- `apps/desktop/src/gpu.rs` — `backend(Glow) => None`, `available_apis()` lista Glow primeiro
  e novos helpers `glow_requires_native_title_bar()`.
- `apps/desktop/src/main.rs` — seleção de renderizador, flag `--software` (re-executa o
  processo com as variáveis de ambiente do Mesa, porque `std::env::set_var` é unsafe e o
  workspace proíbe), relato do driver no primeiro quadro (`logic`), assinatura do
  `on_exit` do eframe vendido.
- `vendor/egui/eframe` — patch local: `glow_integration.rs` registra
  `GL_RENDERER`/`GL_VERSION` quando o contexto fica corrente pela primeira vez e
  `eframe::glow_driver()` expõe isso com segurança (sem `unsafe` no app). Detalhe em
  `vendor/egui/SEREIN-PATCH.md`.
- `crates/ui/locales/en-US/main.ftl` — descrição da opção Graphics API.
- `README.md`, `docs/platform-support.md` — textos atualizados.

## Como usar

- **Padrão**: nada a fazer — a primeira execução já roda em OpenGL 2.1 (glow).
- **Modo software** (Máquina sem driver 3D utilizável, ou driver quebrado):
  `serein --software` — reinicia com llvmpipe.
  - Linux: basta o Mesa (qualquer distro moderna tem).
  - Windows: instale o llvmpipe do [mesa-dist-win](https://github.com/pal1000/mesa-dist-win)
    (opção "deploy with system-wide software rendering"); o flag aplica as variáveis que o
    Mesa usa para escolher o rasterizador.
- **Volta para a GPU moderna**: Configurações → Geral → Graphics API → Vulkan/DirectX 12/
  Metal/OpenGL (wgpu). Aplica ao reiniciar.
- O modo em uso aparece em Configurações → Geral (linha do adaptador) e no `stderr`
  no início do processo.

## Limitações conhecidas no modo glow

1. **Conversão de vídeo no CPU**: o conversor NV12/I420 por WGSL é wgpu-only; no glow o
   fallback de CPU já existente é usado (mesma qualidade, um pouco mais de CPU em
   chamadas com vídeo).
2. **Paint-only presenter desativado**: o "repaint parcial" (apresentar o último pass
   sem rodar a UI) é implementado apenas na integração wgpu do eframe; no glow cada
   quadro de vídeo pede um repaint completo (comportamento padrão do egui).
3. **Cantos arredondados no Linux**: a máscara de recorte da title bar customizada usa um
   `egui_wgpu::Callback`; no glow a janela fica com cantos retos (title bar customizada
   continua funcionando).
4. **Tradução**: a nova descrição da Graphics API foi escrita apenas em `en-US`; as outras
   localidades mantêm o texto antigo até a próxima sincronização de traduções.

Nada disso afeta chats, voz, fóruns, GIFs, uploads, temas ou atalhos.

## Build

Requisitos: Rust 1.100.1 (via `rustup`, o `rust-toolchain.toml` fixa), C/C++ toolchain,
CMake, Git, libclang; no Linux também `pkg-config` com headers de ALSA/Pulse e
WebKitGTK 6.0 (`webkitgtk-6.0-dev`), e Go para o BoringSSL do `btls-sys`.

```sh
cargo build --release -p serein          # binário único, sem Electron
cargo run -p serein -- --software        # teste do modo software
```

Empacotamento (Flatpak, AppImage, NSIS, Nix): siga `docs/platform-support.md` e
`packaging/` do upstream — não foram alterados.

## Como publicar como fork no GitHub

1. No GitHub: **Fork** em `ViceVerse-cz/Serein` (ou `gh repo fork ViceVerse-cz/Serein`).
2. Clone o seu fork e aplique o patch deste diretório:
   ```sh
   git clone https://github.com/<seu-usuário>/Serein.git serein-gl2
   cd serein-gl2
   git am -3 /caminho/serein-gl2.patch   # ou git apply
   git push origin main
   ```
3. O patch cobre apenas os arquivos rastreados; o `FORK.md` deste diretório já faz parte
   do fonte zipado (adicione-o com `git add FORK.md` antes do push, se for usar só o patch).

Licença: MIT OR Apache-2.0, herdada do upstream. Cliente não oficial — leia o aviso do
README original sobre os Termos de Serviço do Discord.
