# QA + ideias de avanço — build atual de Aetheria (22/12/2026)

Rodada só de relatório, sem alterar a build, como autorizado.

## Como foi testado (honesto)
- Código da build atual do Space `jogo-3d-isekai` (`index.html`, 619 KB, script de 7.453 linhas): sintaxe validada (`node --check` OK), presença dos sistemas conferida (Atos até o 5, Forjas do Arroio, dungeons, interiores, minigames de profissão, durabilidade/encantamento, analógico, minimapa).
- Auditoria automática mais recente da build (22/12 20:10 UTC): zero erros de console, zero overflow desktop/mobile, controles alcançáveis; screenshots de título (mobile) e mapa grande conferidas visualmente.
- Harness de lógica do mundo contínuo: **53/53 checks** jogando pelas funções reais (ver `~/workspace/aetheria-mundo-continuo-2026-12-22/qa-saida.txt`).
- **Não verificado nesta rodada**: Redmi A5 real (FPS, multitoque/analógico segurado, áudio/voz ouvidos), RX 550 real, pintura de canvas por frame (o harness mede lógica em stub, ~3,9 ms/frame, não a pintura). Quem decide é o teste do Charles no aparelho deitado.

## Regressão dos bugs já relatados
| Bug relatado | Estado | Evidência |
|---|---|---|
| HUD grande tampando o jogo | Melhorou; risco residual | HUD compacta no topo + barra 1–6; mas são muitos botões (mochila/personagem/profissões/forja/voz/som + A/arma/correr/habilidade) — em tela pequena horizontal pode voltar a tampar |
| Mapa minúsculo | Corrigido | Mapa grande com biomas/estradas/escala km, janela local, legenda, viagem rápida; screenshot atual legível |
| Personagem não andava / sem analógico | Corrigido em lógica | Anda com teclado (35px/1s no harness), analógico + botões A/⚔/CORRER/✨ presentes; segurado/multitoque no aparelho real ainda não provado |
| Ferramenta errada coletando | Corrigido | Espada não corta árvore (aviso + tecla do machado), machado rende madeira, foice coleta na dungeon |
| Texturas brancas (era 3D) | Não se aplica ao pixel art | Arte atual sem branco quebrado nas screenshots; atlas Kenney CC0 + código |
| Dublagem em ciclo/sobreposta | Corrigido em lógica | Diálogo de abertura fecha sem ciclo (guard=8), voz sem sobreposição (0) |
| APK não instalava | Contornado | Navegador é o caminho atual; instalador só quando instalar no Redmi dele |

## Fluxos conferidos
- **Ato 1 até Anômalo**: título → CG → diálogo sem ciclo → andar → ferramenta certa → taverna/interior → baú 1x → cama cura → loja do Tomas. (Rota completa até a Fenda foi provada em builds anteriores; nesta rodada, por código + harness.)
- **Interiores**: 23/23 construções nomeadas com interior mobiliado, NPC dentro sem duplicar, sair no ponto exato da porta, save dentro de casa volta pra dentro.
- **Dungeon**: descobrir (≤20 tiles) → entrar → 3 baús + guardião + armadilhas + coleta com ferramenta certa → sair → reentrar sem duplicar loot/guardião. 24 dungeons, mínimo 1,65 km da aldeia.
- **Fronteira de bioma**: Valdoria→Sylvaris a pé sem loading, tiles misturados na transição, streaming ≤9 chunks (3×3 de 400 m) em 3 pontos do continente.
- **Profissões**: minigame abre no harness; 7 profissões com XP salvo (build anterior), tela de personagem/atributos/habilidades presente no código atual.

## Bugs e riscos encontrados (severidade)
1. **Média — fonte externa do Google Fonts**: única dependência externa da build; na auditoria ela falhou de carregar (rede bloqueada) e o jogo caiu pra fonte reserva. Offline/no Redmi com rede fraca, título e HUD perdem a fonte pixel. Correção barata: embutir a fonte ou aceitar reserva bonita.
2. **Média — título em retrato poluído**: screenshot mobile vertical mostra instruções desktop+celular ocupando metade da tela + aviso "vire o celular". Em horizontal (jeito dele) melhora, mas a primeira impressão vertical é texto demais.
3. **Média — painel do mapa com texto demais**: o mapa grande é legível, mas o painel mistura lore, legenda, estatísticas de chunk/objetos e viagem rápida; em tela de 6,7" horizontal o texto fica pequeno. Separar "mapa" de "detalhes técnicos" (chunk/objetos é debug, não jogador).
4. **Baixa — peso de áudio**: ~5 MB de MP3 de música + cutscene de 637 KB. No Redmi A5/3 GB, carregar tudo de uma vez pesa; streaming por região já existe em conceito — garantir que só a faixa atual baixe/toque.
5. **Baixa — voz depende do aparelho**: dublagem usa voz do navegador/aparelho; sem voz PT-BR instalada, some ou soa robótica. Legenda sempre presente mitiga.
6. **Baixa — link público pode estar atrasado**: builds anteriores registraram link público mostrando versão anterior até republicar; conferir antes de divulgar o link do jogo.
7. **Informativo — desempenho de pintura não medido**: lógica ~3,9 ms/frame em stub; objetos desenhados 43–179/frame nos pontos testados, props ~8–9 mil nos chunks ativos. FPS real no Redmi A5 e na RX 550 continua sendo a incógnita nº 1.

## Ideias de avanço priorizadas (impacto × esforço)
Respeitando: asset por asset com teste do Charles, desempenho primeiro, grátis/leve, sem promessa AAA.

### Fazer primeiro (alto impacto, baixo esforço)
1. **Modo desempenho visível no menu** (Automático/Leve/Normal) com FPS pequeno opcional — ele julga no aparelho e a gente mede junto. Esforço baixo, resolve a incógnita nº 1.
2. **Embutir a fonte pixel** (ou reserva local) — elimina a única dependência externa e o risco offline.
3. **Título limpo em retrato**: esconder instruções desktop no celular, deixar só "Novo jogo" + aviso de virar. Primeira impressão.
4. **Mapa em duas abas** (Mapa | Detalhes): tira debug da frente do jogador, texto maior.

### Depois (alto impacto, esforço médio)
5. **Missões secundárias de NPC + missões aleatórias** (já era o próximo passo registrado): vida no mundo entre atos, reaproveita reputação/eventos existentes.
6. **Diário de missões com objetivo no mapa** (seta/distância já existem no HUD — ligar os dois).
7. **Save em 3 slots + exportar/importar save** (arquivo): protege o progresso dele ao trocar de aparelho/navegador; barato e evita perder tudo.
8. **Acessibilidade**: tamanho de fonte do diálogo, reduzir flashes/partículas (já há `prefers-reduced-motion` no código), analógico maior/menor.

### Mais tarde (impacto alto, esforço alto — só com aprovação dele)
9. **Protótipo online leve** (presença/chat em Brisaflor) — decisão dele: depois dos episódios da série.
10. **Builds separadas Android/PC + zip final** (Android/ instalador, PC/ executável, teto 12 GB RAM/3 GB VRAM, HD ok) — instalador só entra quando instalar no Redmi.
11. **CGs dos Atos 3–5** no padrão motion-comic leve e troca das imagens do livreto.

## Perguntas pro julgamento do Charles no aparelho
1. Andando de Brisaflor pra outro bioma, a fronteira passa sem travar/carregar?
2. O analógico responde segurado, com outro dedo nos botões ao mesmo tempo?
3. HUD em horizontal tampa o jogo ou tá no tamanho certo?
4. Interior da taverna e uma dungeon longe estão no nível que ele quer?
