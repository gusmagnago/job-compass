<!-- Imagem de capa: adicione assets/hero.png (1280×640) e descomente.
<p align="center">
  <img src="assets/hero.png" alt="Job Compass: coach de busca de emprego com IA para o Claude, que encontra vagas, avalia o encaixe e revisa o LinkedIn" width="100%">
</p>
-->

<h1 align="center">Job Compass</h1>

<p align="center"><b>Seu coach de busca de emprego dentro do Claude.</b><br>
Qualquer profissão. Qualquer país. No seu idioma.</p>

<p align="center">
  <a href="https://github.com/gusmagnago/job-compass/releases/latest/download/job-compass.zip"><b>⬇ Baixar a skill</b></a> ·
  <a href="#instale-em-2-minutos">Instalar</a> ·
  <a href="README.md">English</a>
</p>

<p align="center"><sub>Também em: <a href="https://clawhub.ai/gusmagnago/skills/job-compass">ClawHub</a> · <a href="https://skills-hub.ai/skills/job-compass">Skills Hub</a></sub></p>

---

Cansado de rolar sites de vagas e receber recusa minutos depois de se
candidatar? O **Job Compass** é uma skill gratuita para o Claude que pergunta
sobre você uma vez, encontra vagas recentes que combinam, explica *por que*
combinam, avisa antes de uma recusa automática e te ajuda a se candidatar bem.

## O que ela faz

| | |
|---|---|
| 🔎 **Encontra vagas** | Busca em sites de vagas, páginas de carreira das empresas e nos sistemas de recrutamento públicos (Greenhouse, Lever, Ashby) por cargo e localidade. Cole o link de qualquer site de vagas e ela filtra também. |
| 🎯 **Avalia cada vaga** | **Fit**: você passa na triagem? **Coolness**: você amaria a vaga? E um **alerta de triagem** para filtros de visto, idioma, registro profissional ou senioridade que recusam em minutos. |
| 👀 **Uma vaga por vez** | Revise cada vaga como um cartão: candidatar, pular ou depois. Ela aprende com o que você pula. |
| 🧭 **Conhece o mercado local** | País novo? Ela explica onde as pessoas realmente encontram emprego lá, o padrão de currículo (com foto ou sem?) e os hábitos de recrutamento. |
| ✍️ **Ajuda na candidatura** | Currículo adaptado ao país, carta de apresentação, respostas do formulário, pitch para entrevista. Nunca inventa nada. |
| 💼 **Revisa seu LinkedIn** | Compara seu perfil com vagas reais do cargo e da cidade que você quer, reescreve título e "Sobre" e dá dicas de foto. |
| 🔁 **Mudança de carreira e de país** | Modos especiais para quem muda de área, profissões regulamentadas (enfermagem, ensino, direito…) e quem vai morar fora. |

## Instale em 2 minutos

### App do Claude (web, desktop, celular)

Copie o texto abaixo, cole numa conversa nova do Claude e envie:

```text
Instale a skill Job Compass para mim. Leia https://raw.githubusercontent.com/gusmagnago/job-compass/main/skills/job-compass/SKILL.md e salve como uma skill exatamente como está escrita, sem mudar nada. Depois me ajude a encontrar um emprego.
```

O Claude mostra a skill para você revisar. Clique em **Save** (Salvar) e pronto.

<details>
<summary>Não funcionou? Instale manualmente (1 minuto)</summary>

1. No Claude, abra **Settings → Capabilities** e ative **Code execution and file creation**.
2. [Baixe o `job-compass.zip`](https://github.com/gusmagnago/job-compass/releases/latest/download/job-compass.zip). Não descompacte.
3. Vá em **Customize → Skills → + → Create skill → Upload a skill** e escolha o ZIP.

Os nomes estão em inglês, como aparecem no app. Se o seu Claude estiver em português, procure os equivalentes no mesmo lugar.

Depois abra uma conversa nova e diga: **"Me ajuda a encontrar um emprego"**.
</details>

### Claude Code, Cursor, Codex e outros agentes

```bash
npx skills add gusmagnago/job-compass
```

## Exemplo

> **Você:** Sou enfermeira em Portugal e quero trabalhar em Dublin.
>
> **Job Compass:** Enfermagem é uma profissão regulamentada na Irlanda,
> então vamos conferir seu registro primeiro. Enquanto isso, veja como
> os hospitais de lá contratam…

## Quer um quadro visual?

Use o [Job Search Tracker](https://github.com/gusmagnago/job-search-tracker),
opcional: um quadro estilo Bauhaus com arrastar e soltar e uma caixa de
triagem. O Job Compass exporta um `jobs.json` para ele.

## Testou? Conta pra gente

Dois minutos de feedback deixam a próxima versão melhor: o que funcionou, onde você travou, sua profissão e seu país. Pode responder em português.

**[Dar feedback →](https://github.com/gusmagnago/job-compass/issues/new?template=feedback.yml)**

## Princípios

- **Quem se candidata é sempre você.** Ela nunca envia nada por você.
- **Nenhuma experiência inventada.** Adaptar é escolher e reescrever o que é verdade.
- **Só fontes públicas.** Sem login, sem raspar o LinkedIn.

## Contribua

Sabe como funciona a contratação no seu país ou na sua área? Adicione ao
mapa de fontes ou às notas por área no [`SKILL.md`](skills/job-compass/SKILL.md)
e abra um pull request. É assim que ela melhora para todo mundo.

## Licença

MIT © Gustavo Magnago
