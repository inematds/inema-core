# CONTINUAR — inema-core (parado em 03/12/2026 por limite de uso)

Pedido do Nei: "quero um projeto novo [PDF inema_core_arquitetura] use esta visao monte um guia completo ajudando as pessoas pensar sobre o assunto e construir suas solucoes - referencie os projetos q ele cita, mantenha o pdf disponivel no projeto como referencia".

## Feito
- Pasta + git (autor inematds), PDF em `docs/inema-core-arquitetura.pdf`.
- `kit/inema-core/motor.py` (motor de EXEMPLO, sem IA; comandos novo/rodar/fila/aprovar/status/relatorio). AINDA SEM TESTE.
- Imagens em geração/geradas pelo Codex: capa + `guia/assets/banner*.jpg` (PT/EN/ES, live + grade) e perfis em
  `/tmp/claude-1000/s/715818525475/scratchpad/img/quem/{criador,gestor,tecnico}.png` (copiar para `guia/assets/quem-*.jpg`, 760px, ffmpeg -q:v 4; scratch pode sumir). Conferir no log da capa que saiu `codex/image_gen` (flux local proibido sem aprovação).

## Falta (ordem)
1. Kit: AGENTS.md e agentes/{planejador,executor,verificador,cultivador}.md (texto do PDF), POLITICA.md, config.json,
   workflows/exemplo.json (motor coletar → agente criar-resumo → verificador revisar-conteudo → motor publicar) + motores/*.sh,
   workflows/gitbombando.exemplo-pdf.json (ilustrativo), pastas vazias, `testes/test_motor.py` (aguardando agente, retry/falha, espera, AL4 aprovar, não refaz etapa). Rodar o teste.
2. Guia v2 `guia/index.html` partindo de `~/projetos/espera-sem-voce/guia/index.html` (CSS + motor dos diagramas; `.hero .f2{align-self:start}`).
   Hero: marcão "INEMA Core" + "núcleo de agentes cultivados"; manchete "Seus agentes são ilhas. / Um núcleo liga todos. / Cada erro vira melhoria."
   Seções: EM UMA FRASE · PARA QUEM (3) · COMO FUNCIONA (7 camadas) · OS 6 MÓDULOS (faixa com diagrama + projetos) · QUESTÕES (quantos agentes; quanto de IA 30/70 = simulação; AL3→AL5; e se cair: pasta do trabalho; juntar tudo? não) · PENSE O SEU (calculadora + 7 perguntas + roteiro 7 passos) · ANTES DE COMEÇAR · NA PRÁTICA (pedido para colar) · OS 17 PROJETOS · FATO × PROPOSTA · PERGUNTAS · fecho. Marca `<!-- VIDEO: ... -->`. Link ao PDF em tudo.
3. Mapa dos projetos (só URLs 200, conferidas 03/12): OpenPCBot→openpcbotv3/guia · INEMACCBOT→inemaccbot/guia · EngineBridge→enginebridge/guia ·
   PromoAvatar3, GitBombando, EventosExtremosPub, RefazVideo, YT-Pub-X3, Execução Longa → <repo>/guia · Session Handoff→skillmanager3x/guia ·
   Espera Sem Você e Vigia→espera-sem-voce/guia · Observador→agente do loop-r · IA Cultivada→inematds.github.io/iacultivada/ (raiz) + repo ia-cultivada-framework (sem Pages) ·
   Sistemas de melhorias→zelador (+ sil-loop-r) · LOOP-R→loop-r/guia · RSI→rsi/guia. Mapeamento a confirmar com o Nei.
4. README PT/EN/ES (O que é, guia, PDF, processo do início ao fim, Instalação técnica), PLAYBOOK.md, CLAUDE.md com bloco Self-learning.
5. `pronto-para-revisar.py`, tradução EN/ES via `inema-traduz`, revisor independente, repo público inematds/inema-core (remoto SSH), Pages via Actions, conferir 3 URLs + PDF.
6. Próximos (não pedidos): portal, Telegram, vídeo.
