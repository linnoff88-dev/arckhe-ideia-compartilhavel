# Idea compartible

[![Idea compartible](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-ideia-compartilhavel/guia/es/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## Qué es

Un método gratuito para quienes tienen un producto o un negocio pequeño y quieren que sus clientes saquen el celular y les muestren a sus amigos cómo reciben el producto. Describes tu negocio a una IA creativa (una IA conversacional, como Claude o ChatGPT) y recibes tres trucos de entrega, cada uno con una escena de 10 segundos, el costo y una prueba con 10 clientes. No necesitas programar. Solo tienes que copiar y completar la instrucción. El método no promete que la escena se haga viral. La prueba te permite ver si funciona con tus clientes.

## 📖 Guía de uso

Guía completa (página de presentación y paso a paso): **https://linnoff88-dev.github.io/arckhe-ideia-compartilhavel/guia/es/**

## La instrucción para pegar en tu IA

Cambia solo lo que está entre corchetes:

```
Eres especialista en estrategia creativa de productos. Te voy a describir un negocio y quiero una propuesta de innovación que haga que los clientes quieran grabar y compartir.

Negocio y producto: [qué vendes, en 2 líneas]
Cliente típico y ocasión de compra: [quién compra y cuándo]
Precio y margen aproximados: [valor]
Restricciones: [presupuesto para el truco, normas sanitarias, espacio, equipo]
Dónde comparte contenido el cliente: [Instagram, TikTok, WhatsApp...]

Usa este método: el producto de siempre, tal como está + un truco al entregarlo que cree una escena de revelación + escena en vertical de hasta 10 s + un motivo claro para que el cliente grabe + alcance sin anuncios.

Propón 3 ideas. Para cada una:
1. El truco, en una frase.
2. La escena de revelación, cuadro por cuadro, en 10 s.
3. Por qué alguien que no tiene relación con el negocio volvería a publicar el video.
4. Costo del truco por unidad y cómo probarlo con 10 clientes en una semana.
5. La métrica de la prueba: cuántos videos publicaron los clientes por su cuenta.
6. Riesgos: derechos de autor, seguridad, higiene y expectativas.
7. Texto y hashtag que el cliente podría usar en su publicación.

Reglas: no prometas que el video se hará viral ni inventes cifras de alcance. Si la idea ya existe en el mercado, dilo. Dale prioridad a la que cueste menos probar.
```

## Contenido

- [`metodo.md`](metodo.md): los 5 elementos, la prueba de 5 preguntas, los límites y la instrucción maestra.
- [`exemplos/`](exemplos/): `01-torta-princesa.md` (análisis de un caso que circula en redes), `02-oficina.md` y `03-livraria.md` (negocios ficticios). GPT 6.3 Astra, una IA de OpenAI utilizada mediante la suscripción de Codex, escribió las ideas a partir de la instrucción maestra. Los costos son estimaciones del modelo.
- [`guia/`](guia/): la página de la guía en portugués, inglés y español.

---

## Instalación técnica

El método está escrito en texto y no requiere instalar programas ni dependencias. Para usarlo, basta con una IA conversacional (desde el sitio web, la app, Claude Code o Codex). La guía es HTML estático en `guia/` (PT), `guia/en/` y `guia/es/`. GitHub Pages la publica desde la raíz de la rama `main` mediante el flujo de trabajo en `.github/workflows/pages.yml`.

En este proyecto, el modelo creativo se usa exclusivamente mediante la suscripción de Claude Code o Codex, sin recurrir a una API. Cada archivo de `exemplos/` indica qué modelo lo escribió.

## El proceso, de principio a fin

1. 🧠 **Caso de partida**. El ejemplo 1 analiza y resume un video corto de una pastelería sobre el pastel de muñeca princesa. Completado.
2. 🧠 **Método**. `metodo.md` reúne los 5 elementos, la prueba de 5 preguntas y la instrucción maestra. Completado.
3. 🤖 **Ejemplos 2 y 3**. Se ejecutó la instrucción maestra con la suscripción de Codex (`echo "<instrucción completada>" | codex exec --skip-git-repo-check -`) para un taller y una librería ficticios. Completado.
4. 🧠 **Guía en portugués**. Se armó con `python3 ~/.claude/skills/projetos-landing-guia/assets/novo-guia.py ideia-compartilhavel --monta`, se crearon los banners y las fotos con `image_gen` de Codex (`gerar-banner.sh`) y se verificó con `python3 ~/projetos/wifi/scripts/pronto-para-revisar.py ideia-compartilhavel`. Completado.
5. 🤖 **Revisión independiente**. Se usó `claude -p` con la plantilla de `~/.claude/runbooks/revisor-independente.md` y se registró la calificación con `revisor-nota.py`. Completado.
6. 🤖 **Inglés y español**. Se usó `novo-guia.py ideia-compartilhavel --idiomas` (traductor central `arckhe-traduz`) y se generaron banners para cada idioma (`gerar-banner.sh --lang en|es`). Completado. Las versiones en inglés y español pasaron la verificación.
7. ⚙️ **Publicación**. Se ejecutó `git push` en `main`. GitHub Pages publica automáticamente mediante el flujo de trabajo. Completado (15/12/2026).
8. 🤖 **Videos de demostración**. Se hará uno por ejemplo con `/explicavideo` en inemaccbot. Se agregarán a la sección de videos de la guía en los tres idiomas y a este README. Pendiente.
9. 🧠 **Portal y redes**. Después de los videos, se agregará una tarjeta en arckhe (`atualiza-portal`) y se publicará en Telegram ARCKHÉ AI.VIBE, Instagram y TikTok. Pendiente.

Tres formas de consultar el proyecto: Roadmap (este README, la guía y `metodo.md`) · Playbook (la instrucción maestra sirve de paso a paso, ya que no hay una implementación técnica que reproducir) · Kit (este repositorio).