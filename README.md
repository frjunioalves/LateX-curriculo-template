# Template de Currículo ATS-Friendly (LaTeX)

[![Abrir no Overleaf](https://img.shields.io/badge/Overleaf-Abrir%20Template-47A141?style=for-the-badge&logo=overleaf&logoColor=white)](https://www.overleaf.com/project/6a602bf4ad565173f09f9b3f/share#1b64817ad95fdbb69f4771dee61574451eeb8867348f8d19)
![LaTeX](https://img.shields.io/badge/LaTeX-pdflatex-008080?style=for-the-badge&logo=latex&logoColor=white)
![Idioma](https://img.shields.io/badge/Idioma-Português%20(BR)-1A5276?style=for-the-badge)

Template minimalista de currículo em **LaTeX** (em português) projetado especificamente para máxima compatibilidade com sistemas de rastreamento de candidatos (**ATS — Applicant Tracking Systems**) e leitura rápida por recrutadores, com foco na área de tecnologia/desenvolvimento de software.

---

## Por que este template é ATS-Friendly?

- **Layout de coluna única:** evita tabelas complexas, caixas flutuantes, ícones gráficos e barras de progresso que costumam embaralhar a leitura automática.
- **Texto 100% extraível em Unicode:** utiliza `\input{glyphtounicode}` e `\pdfgentounicode=1`, garantindo que acentos e caracteres especiais em português sejam lidos corretamente.
- **Ligaduras desativadas:** desabilita ligaduras tipográficas (`fi`, `fl`, `ff`) via `microtype` para evitar palavras quebradas na indexação pelo ATS.
- **Metadados PDF configuráveis:** permite definir título, autor, assunto e palavras-chave (`pdfkeywords`) diretamente no arquivo PDF gerado.
- **Design limpo em 1 página (A4):** margens equilibradas, tipografia legível (`lmodern`) e links clicáveis sem bordas visuais (`hidelinks`).

---

## Como usar

### Opção 1: Editar online no Overleaf (Recomendado)

Não precisa instalar nada no seu computador:

1. Acesse o projeto no Overleaf: **[Abrir Template no Overleaf](https://www.overleaf.com/project/6a602bf4ad565173f09f9b3f/share#1b64817ad95fdbb69f4771dee61574451eeb8867348f8d19)**
2. No canto superior esquerdo, clique em **Menu → Copy Project** (Copiar Projeto) para criar a sua própria cópia editável.
3. Preencha seus dados no bloco `DADOS PESSOAIS` e edite as seções com suas experiências.
4. Recompile (`Ctrl + S`) e clique em **Download PDF**.

### Opção 2: Compilar localmente

Se preferir compilar na sua máquina, instale uma distribuição LaTeX (**TeX Live** no Linux/macOS ou **MiKTeX** no Windows).

No Ubuntu/Debian, por exemplo:

```bash
sudo apt update
sudo apt install texlive-latex-base texlive-latex-extra texlive-lang-portuguese
```

Depois, compile o arquivo:

```bash
pdflatex curriculo_template.tex
```

O PDF será gerado como `curriculo_template.pdf` no mesmo diretório.

---

## Estrutura do Template

O arquivo [`curriculo_template.tex`](./curriculo_template.tex) já vem comentado com dicas de preenchimento e exemplos prontos:

| Seção | O que contém |
|---|---|
| **Dados Pessoais** | Macros centralizadas (`\Nome`, `\Titulo`, `\Cidade`, `\Telefone`, `\Email`, `\LinkedIn`, `\GitHub`) — basta editar um único bloco no topo do arquivo. |
| **Resumo Profissional** | Modelo em 3–4 linhas combinando cargo/experiência, stack principal e uma conquista quantificada. |
| **Experiência Profissional** | Exemplos estruturados nos métodos **STAR** e **XYZ (Google)**, com foco em impacto e métricas. |
| **Competências Técnicas** | Habilidades agrupadas por categoria (Linguagens/Frontend, Backend, Bancos de Dados, Cloud/DevOps, Ferramentas). |
| **Projetos** | Estrutura voltada para **Problema → Arquitetura/Destaque Técnico → Stack + Link**. |
| **Formação e Atividades** | Graduação/tecnólogo e atividades complementares (monitoria, extensão, iniciação científica). |

---

## Personalização Rápida

- **Cor de destaque:** altere o código hexadecimal na definição de `accent`:
  ```latex
  \definecolor{accent}{HTML}{1A5276}
  ```
- **Metadados do PDF:** atualize `pdftitle`, `pdfauthor`, `pdfsubject` e `pdfkeywords` no bloco `\usepackage[...]{hyperref}` com seu nome e as palavras-chave da vaga desejada.
- **Macros auxiliares disponíveis:**
  - `\entrada{Empresa ou Projeto}{Período}` — título em negrito à esquerda e período alinhado à direita.
  - `\subentrada{Cargo}{Período}` — subtítulo em itálico com período à direita.
  - `\begin{bullets} ... \end{bullets}` — lista com espaçamento compacto otimizado para 1 página.

---

## Dicas de Preenchimento para ATS

1. **Use verbos de ação e métricas:** prefira *"Reduzi o tempo de resposta de consultas críticas em 85%"* em vez de *"Responsável por manter o banco de dados"*.
2. **Adapte palavras-chave à vaga:** alinhe os termos da seção *Competências Técnicas* e do campo `pdfkeywords` com a descrição da vaga.
3. **Teste o PDF gerado:** abra o PDF final, pressione `Ctrl + A` e `Ctrl + C`, e cole em um bloco de notas — se o texto vier limpo e na ordem correta, o ATS também conseguirá lê-lo sem problemas.

---

## Licença

Uso livre para fins pessoais e profissionais. Sinta-se à vontade para fazer fork, adaptar e compartilhar!
