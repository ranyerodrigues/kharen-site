# Site da Kharen Henriques de Oliveira, psicóloga

Site estático (HTML puro, sem build), publicado pelo GitHub Pages em https://ranyerodrigues.github.io/kharen-site/ (decisão de 05/12/2026: manter no GitHub; a migração para o Cloudflare Pages foi suspensa). O repositório é público, porque o GitHub Pages gratuito exige isso.
Este repositório é a fonte única do código do site. As decisões do projeto ficam no vault do Obsidian (notas 00 a 13); aqui vai só o que afeta o site.

## Arquivos

1. `index.html`: página única. Estilos e textos ficam no próprio arquivo.
2. `politica-de-privacidade.html`, `politica-de-cookies.html`, `termos-de-uso.html`, `404.html` (página de erro; caminhos começam com `/kharen-site/` por causa do endereço do GitHub Pages e mudam quando houver domínio próprio).
3. `fontes/`: Cormorant Garamond (títulos), Jost (texto), Allura (cursiva). Sem fontes externas.
4. `marca/`: logos, símbolo, ícone, ilustrações, fotos (`kharen-foto-topo.jpg` no topo, camisa branca e caderno; `kharen-foto-sobre.jpg` em Sobre mim, blazer escuro e modelo de cérebro), `kharen-foto-trajetoria.jpg` (Minha trajetória, suéter branco no sofá, recebida em 05/12/2026) e `kharen-compartilhamento-v3.jpg` (prévia de link, 1200x630, paleta oliva, título do topo e a foto da trajetória; montada a partir de um HTML de 1200x630 renderizado no Playwright com as fontes locais).
5. `_headers` e `robots.txt`: preparados para o Cloudflare Pages, sem efeito no GitHub Pages (que ignora `_headers` e só lê `robots.txt` na raiz do domínio). Ficam para uma eventual migração ou domínio próprio. `sitemap.xml` lista as quatro páginas públicas (a 404 fica fora e mantém `noindex`).
6. Publicação: tudo o que entra no repositório fica público no GitHub Pages, inclusive `.claude/`, `.mcp.json` e este arquivo. Nada sensível entra aqui.
7. `.claude/skills/` (copiadas em 05/12/2026): skills de design e animação de Emil Kowalski (github.com/emilkowalski/skills, MIT); `impeccable` (github.com/pbakaus/impeccable, Apache 2.0; o motor de verificação é baixado do GitHub no primeiro uso e o gancho automático fica desligado); `design-taste-frontend` (github.com/Leonxlnx/taste-skill, MIT, sem a pasta `assets` de 38 MB com fotos e renders de banco, que não servem aqui); `frontend-design` e `webapp-testing` (github.com/anthropics/skills). Valem as regras deste arquivo quando houver conflito: movimento calmo, sem bibliotecas externas, fotos reais da Kharen (nunca fotos de banco), textos aprovados por ela e respeito a "reduzir movimento" (público ansioso).
8. `.mcp.json`: servidor MCP do Playwright (navegador sem janela, usa o Chromium já instalado em /opt/pw-browsers). Ele não abre arquivos locais (`file:`); use um endereço publicado ou um servidor local.

## Direção visual (aprovada em 05/12/2026, segunda revisão)

1. Paleta Oliva (aprovada em 05/12/2026, substitui a Sálvia e a Argila do mesmo dia). Oliva #5B6339 (botões, ícones, links; branco sobre ele tem contraste de cerca de 6:1), escura #40452A (rodapé), média #7C8455, clara #A3A983. Blocos grandes: faixa da citação #626A3E e agendamento #555C35 a #3D4227. Neutros marfim levemente oliva: fundos #F8F8F2, #F0F0E6 e #F4F4EA a #E7E8D6 (topo); linhas #E5E5D8; títulos #2A2C1E; texto #4E5042. Troca de cores sempre pelo mapa de cores do script de paleta, nunca à mão cor por cor.
2. Acento quente em argila suave, só em doses pequenas: o itálico do título ("silêncio", #9A6448; título e parágrafo do topo são texto da Kharen de 05/12/2026) e as linhas finas (#C29374). Logo do cabeçalho: `kharen-logo-cabecalho-oliva.svg` (original). Ilustração do "Como funciona": `kharen-ilustracao-mesa-oliva.svg` (neutros ajustados à paleta). Ilustração de "Minha abordagem": `kharen-ilustracao-iceberg-oliva.svg` (só o iceberg, ponta acima da água e parte maior abaixo; legenda "Como um iceberg: o que aparece é só uma parte."). As versões em sálvia continuam na pasta, sem uso.
3. Topo com profundidade: três pilares (foto do topo, foto do Sobre e coluna oliva com o símbolo) em perspectiva, selos de vidro ("Escuta acolhedora", "Psicanálise clínica", "On-line e presencial") e sombra no chão. A cena gira no máximo cerca de 7 graus seguindo o mouse, só em computador; no celular fica parada.
4. Situações em acordeão: todos fechados ao abrir a página, cada grupo com "Saiba mais" (vira "Fechar"); um grupo aberto por vez, itens descem com leve giro. Valores só com os quatro ícones em bloco com relevo, sem título (o título "Um cuidado feito para você" saiu em 05/12/2026); ordem depois do topo: valores, "Minha abordagem: Psicanálise Clínica" e "Minha trajetória" (o antigo Sobre, com uma só foto, fixa ao rolar no computador, e o texto da Kharen de 05/12/2026 em etapas 01 Enfermagem, 02 Psicologia e 03 Hoje, cada uma com título, frase em negrito e parágrafos; não reescrever); cartões com sombra em camadas.
5. A frase "A Enfermagem me aproximou do cuidado com o outro..." (texto da Kharen, 05/12/2026; a segunda ocorrência de "cada pessoa" virou "cada um", a pedido) tem faixa própria em oliva, com letras claras: é o elemento autoral do site. A formação (graduação em Psicologia pela Faculdade Pitágoras de Ipatinga e pós-graduação em Psicanálise Clínica pela Facuminas) aparece só no cartão do registro profissional (Sobre). Abaixo dos botões do topo não há linha de registro (o CRP fica no cabeçalho do registro, no rodapé e nas metas). "Minha abordagem" tem título centralizado e, abaixo, iceberg e texto lado a lado, centralizados verticalmente. A seção de situações não tem subtítulo. Agendamento compacto (05/12/2026): à esquerda título, botão da agenda, três selos (45 min; confirmação de horário, valor e modalidade; adolescentes agendados pelo responsável), "Fale direto" só com ícones e o aviso de privacidade; à direita o formulário em cartão, com escolhas em botões segmentados e botão cheio "Enviar pelo WhatsApp". O bloco de agendamento é o outro bloco escuro.
6. Movimento: selos flutuando devagar, entrada das seções com leve inclinação, giro da cena do topo. Tudo desliga com "reduzir movimento".
7. Fotos: o topo usa a foto do topo e a do Sobre; Minha trajetória usa a foto do sofá. Com fotos novas do consultório, rever o topo.
8. A imagem de compartilhamento foi refeita em 05/12/2026 (`kharen-compartilhamento-v3.jpg`; nome novo para o WhatsApp não reaproveitar a prévia antiga). Ao mudar o título do topo, refazer.

## Identidade

1. Nome no texto: Kharen Henriques de Oliveira. Marca visual: "Kharen Oliveira".
2. Sempre "psicóloga" e "CRP-MG 04/80396" em toda página.
3. Formação: Psicologia (Faculdade Pitágoras de Ipatinga, 2024) e pós-graduação em Psicanálise Clínica (Facuminas).
4. Diferencial: mais de 10 anos de cuidado na Enfermagem, apresentados como trajetória, nunca como experiência clínica em psicologia. Não citar empresas ou obras.
5. Público: adolescentes (com o responsável legal), jovens e adultos (decisão de 05/12/2026: não anunciar atendimento a idosos). Sem atendimento a crianças.
6. On-line para todo o Brasil e presencial em Ipatinga-MG.
7. Horário: segunda a sábado, em horário comercial; à noite conforme a agenda (decisão de 04/12/2026: a Kharen sai do emprego no lançamento; substitui "só noite e sábado" da nota 02).
8. Sessões de 45 minutos (decisão de 04/12/2026, substitui os 50 minutos definidos antes no mesmo dia).
9. Contato: WhatsApp (31) 98896-1256 e kharenoliveirapsi@gmail.com.
10. Preço não aparece no site (Código de Ética, art. 20, "d", e decisão da nota 02). Valores são informados no primeiro contato. Tabela de valores ainda em elaboração (04/12/2026).

## Regras de texto

1. Termo principal: "terapia". Nunca "psicoterapia" nem "telemedicina".
2. "Análise" não aparece mais como sinônimo (o parágrafo saiu em 05/12/2026). A seção Abordagem se chama "Minha abordagem: Psicanálise Clínica" e usa o texto da Kharen sem alterações (aprovado em 05/12/2026: "Nem sempre aquilo que nos faz sofrer está inteiramente claro para nós..."). Não simplificar nem reescrever. Sem comparar com outras abordagens.
3. Tratamento por "você". Evitar "te" e marcadores como "(a)".
4. Sem promessa de cura, prazo ou resultado. Sem depoimentos. Sem preço ou desconto.
5. "Especialista" e "psicanalista" não são usados no site enquanto não houver título ou formação que os sustente. Os arquivos `kharen-logo-horizontal-*` e `kharen-logo-vertical-oliva` ainda trazem "Psicanalista" desenhado no logo: não usar no site.
6. Aviso de que não é serviço de emergência (CVV 188, SAMU 192) deve permanecer.
7. Texto oficial é da Kharen (nota 10 do vault): mudanças de conteúdo precisam da aprovação dela.
8. Dúvidas (aprovado em 05/12/2026): seis perguntas, só as que o resto do site não responde (primeira sessão, tempo de terapia, sigilo, adolescentes, valor, recibo). Não voltar a listar o que já aparece em outras seções.

## Privacidade

Sem cookies, sem rastreadores, sem chamadas externas. O formulário não guarda dados: monta a mensagem e abre o WhatsApp. Qualquer mudança nisso exige atualizar as três páginas legais.

## Pendências antes do lançamento

1. WhatsApp em `NUMERO` no fim do `index.html` e nos links `wa.me`: 5531988961256, com o 9 na frente (informado como 8896-1256). Testado e confirmado em 05/12/2026.
2. E-mail em Gmail; a nota 04 previa e-mail no domínio próprio.
3. Link do Instagram no rodapé (removido até existir o perfil).
4. Plataforma de videochamada na política de privacidade ("[a definir]").
5. Lançamento (05/12/2026): o `noindex` saiu das páginas e cada uma tem `canonical`. Lançado com risco aceito pelo Ranye: agenda ainda na conta de teste e em UTC (troca adiada). Em 05/12/2026 o WhatsApp foi testado e a Kharen aprovou textos, notas do agendamento, legenda do iceberg, trajetória e paleta. Domínio definitivo: trocar `canonical`, `og:url`, `og:image` e o `sitemap.xml`, e o `robots.txt` passa a valer.
6. Agenda on-line (decisão de 04/12/2026: manter a agenda do Google; agenda própria com Supabase adiada para depois do lançamento): no fim do `index.html`, `AGENDA` (link curto, nova aba) e `AGENDA_EMBED` (endereço do código de incorporação, com `?gv=true`). A agenda abre dentro da página só quando a pessoa toca no botão; antes disso, nada é enviado ao Google (é o que a política de cookies promete). Hoje os dois links são da conta de teste do Ranye: trocar pelos da conta da Kharen antes do lançamento. `frame-src` do CSP libera só https://calendar.google.com. O cabeçalho da página do Google é escondido cortando o topo do quadro (função `ajustar`), e o quadro recebe a altura inteira da página do Google para não criar rolagem interna no celular. Cortes e alturas foram medidos em 05/12/2026 com a conta de teste e precisam ser medidos de novo com a conta da Kharen. Na conta do Google, ajustar o fuso para Brasília (hoje aparece UTC).
7. Seção de agendamento (05/12/2026): a agenda é a ação principal; o formulário do WhatsApp fica como alternativa ("Prefere conversar antes?"). As notas abaixo do botão (compactadas em 05/12/2026: sessões de 45 minutos; confirmação, valor e modalidade informados depois da escolha do horário; adolescentes agendados pelo responsável) foram aprovadas pela Kharen em 05/12/2026 e descrevem um processo que ela tem de seguir de fato.
