# skill-claude-code

Backup das skills do Claude Code do Matheus. Espelho de `~/.claude/skills/`.

## Skills

| Skill | O que faz |
|---|---|
| **higgsfield-generate** | Imagem/vídeo via Higgsfield AI (Seedance 2.0, GPT Image 2, Nano Banana, Marketing Studio, Virality Predictor). CLI `higgsfield`. |
| **higgsfield-soul-id** | Treina rosto (Soul Character) → `reference_id` pra consistência de identidade em vídeo/imagem. |
| **higgsfield-product-photoshoot** | Fotos de produto brand-quality (studio, lifestyle, hero banner, ad creative). |
| **higgsfield-marketplace-cards** | Cards de listagem e-commerce (imagem principal, secundárias, A+ content). |
| **seedance** | Motion graphics "liquid glass"/Apple-keynote via **fal.ai** (Seedance 2.0). Anima screenshots de UI. Precisa `FAL_KEY`. |
| **veo** | Geração de vídeo Google Veo 2/3/3.1 (text-to-video, image-to-video, extend). Tem `package.json` → rodar `npm install`. |
| **veo3-prompter** | Escrita de prompts cinematográficos pro Veo 3.1 (técnicas de câmera, áudio, timestamps). |
| **kling** | Prompts profissionais pro Kling AI (V3/O3/2.6/2.5 Turbo): storyboards multi-shot, câmera, áudio sincronizado. |
| **frontend-design** | Interfaces frontend distintas e polidas, fugindo do "AI genérico". |
| **webapp-testing** | Testar/automatizar web apps locais via Playwright (screenshots, logs, debug de UI). |
| **supabase-postgres-best-practices** | Otimização de performance e boas práticas de Postgres/Supabase. |

## Restaurar em outra máquina

```bash
git clone https://github.com/matheusfreixopereira-hue/skill-claude-code.git
cp -r skill-claude-code/* ~/.claude/skills/   # ou copiar só as que quiser
# Skills com package.json (ex.: veo): cd ~/.claude/skills/veo && npm install
```

> Skills com dependências (`node_modules`) não são versionadas — reinstalar com `npm install` onde houver `package.json`.
