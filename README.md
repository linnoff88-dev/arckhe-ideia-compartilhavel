# Ideia compartilhável

[![Ideia compartilhável](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-ideia-compartilhavel/guia/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## O que é

Um método gratuito para quem tem um produto ou um negócio pequeno e quer que o cliente pegue o celular e mostre a entrega para os amigos. Você descreve o seu negócio para uma IA criativa (uma IA de conversa, como o Claude ou o ChatGPT) e recebe três truques de entrega, cada um com a cena de 10 segundos, o custo e um teste com 10 clientes. Não precisa programar: é um pedido para copiar e preencher. Não há promessa de viralizar; o teste mostra se a cena funciona com o seu cliente.

## 📖 Guia de uso

Guia completo (landing + passo a passo): **https://linnoff88-dev.github.io/arckhe-ideia-compartilhavel/guia/**

## O pedido para colar na sua IA

Troque só o que está entre colchetes:

```
Você é um estrategista criativo de produto. Vou te dar um negócio e quero uma proposta de inovação que faça os clientes quererem gravar e compartilhar.

Negócio e produto: [o que você vende, em 2 linhas]
Cliente típico e ocasião de compra: [quem compra, quando]
Preço e margem aproximados: [valor]
Restrições: [orçamento para o truque, vigilância sanitária, espaço, equipe]
Onde o cliente já compartilha: [Instagram, TikTok, WhatsApp...]

Use este método: produto comum intacto + um truque de entrega que vira cena de revelação + cena de até 10 s e vertical + motivo claro para o cliente gravar + alcance sem anúncio.

Entregue 3 ideias. Para cada uma:
1. O truque, em uma frase.
2. A cena de revelação, quadro a quadro, em 10 s.
3. Por que alguém sem relação com o negócio repostaria.
4. Custo do truque por unidade e como testar com 10 clientes em uma semana.
5. A métrica do teste: quantos vídeos os clientes postaram sozinhos.
6. Riscos: direitos autorais, segurança, higiene, expectativa.
7. Legenda e hashtag que o cliente poderia usar.

Regras: não prometa viralização nem invente números de alcance. Se a ideia já existe no mercado, diga. Priorize a que custa menos para testar.
```

## Conteúdo

- [`metodo.md`](metodo.md): os 5 elementos, o teste de 5 perguntas, os limites e o pedido mestre.
- [`exemplos/`](exemplos/): `01-torta-princesa.md` (leitura de um caso que circula nas redes), `02-oficina.md` e `03-livraria.md` (negócios inventados; as ideias foram escritas pelo GPT 6.3 Astra, uma IA da OpenAI usada pela assinatura do Codex, a partir do pedido mestre; custos são estimativas do modelo).
- [`guia/`](guia/): a página do guia em português, inglês e espanhol.

---

## Instalação técnica

Não há programa nem dependência: o método é texto. Para usar, basta uma IA de conversa (pelo site, aplicativo, Claude Code ou Codex). O guia é HTML estático em `guia/` (PT), `guia/en/` e `guia/es/`, publicado pelo GitHub Pages (workflow em `.github/workflows/pages.yml`, servindo a raiz da branch `main`).

Escolha do modelo criativo: neste projeto, só pela assinatura (Claude Code ou Codex), nunca por API. Cada arquivo de `exemplos/` diz qual modelo escreveu.

## O processo, do início ao fim

1. 🧠 **Caso de partida**: um vídeo curto de uma confeitaria (a torta da boneca-princesa) lido e resumido no exemplo 1. Feito.
2. 🧠 **Método**: `metodo.md` com os 5 elementos, o teste de 5 perguntas e o pedido mestre. Feito.
3. 🤖 **Exemplos 2 e 3**: o pedido mestre rodado no Codex da assinatura (`echo "<pedido preenchido>" | codex exec --skip-git-repo-check -`) para uma oficina e uma livraria inventadas. Feito.
4. 🧠 **Guia PT**: `python3 ~/.claude/skills/projetos-landing-guia/assets/novo-guia.py ideia-compartilhavel --monta`, banners e fotos pelo Codex `image_gen` (`gerar-banner.sh`), conferência com `python3 ~/projetos/wifi/scripts/pronto-para-revisar.py ideia-compartilhavel`. Feito.
5. 🤖 **Revisor independente**: `claude -p` com o modelo de `~/.claude/runbooks/revisor-independente.md`; nota em `revisor-nota.py`. Feito.
6. 🤖 **EN e ES**: `novo-guia.py ideia-compartilhavel --idiomas` (tradutor central `arckhe-traduz`) e banners por idioma (`gerar-banner.sh --lang en|es`). Feito; conferências EN e ES aprovadas.
7. ⚙️ **Publicação**: `git push` na `main`; o GitHub Pages publica sozinho pelo workflow. Feito (15/12/2026).
8. 🤖 **Vídeos de demonstração**: um por exemplo, pelo `/explicavideo` no inemaccbot; entram na seção de vídeo do guia (3 idiomas) e aqui no README. Pendente.
9. 🧠 **Portal e redes**: card no arckhe (`atualiza-portal`), Telegram ARCKHÉ AI.VIBE e Instagram/TikTok, depois dos vídeos. Pendente.

Visões: Roadmap (este README, o guia e `metodo.md`) · Playbook (não há construção técnica a repetir; o pedido mestre é o passo a passo) · Kit (este repo).
