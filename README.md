# paper-eda-cic-ids2017-pcap — paper IEEE em PT-BR

Paper em LaTeX (formato IEEE conference, PT-BR) para o trabalho de EDA
sobre o PCAP do CIC-IDS2017. Este projeto **depende** do projeto de
análise [eda-cic-ids2017-pcap](https://github.com/AndreRibeir0/eda-cic-ids2017-pcap),
que gera as figuras e tabelas usadas aqui.

## Origem do template

A classe e a estrutura seguem o template oficial **IEEE Conference**
(`IEEEtran`), disponibilizado em
[../../IEEE_Conference_Template/](../../IEEE_Conference_Template/). Todo o
texto de exemplo do template (instruções para `LaTeX`, autores fictícios,
equações de Bessel, tabela e bibliografia de exemplo) foi removido e
substituído por conteúdo em PT-BR derivado do projeto de análise.

## Arquivo principal

- [main.tex](main.tex) — ponto de entrada. Abrir no Overleaf como "main".

## Estrutura

```
paper-eda-cic-ids2017-pcap/
├── main.tex                  # documento principal (IEEEtran, conference)
├── IEEEtran.cls              # classe oficial IEEE (cópia local)
├── references.bib            # referências em formato BibTeX
├── sections/
│   ├── 01-introducao.tex
│   ├── 02-dataset.tex
│   ├── 03-metodologia.tex
│   ├── 04-resultados.tex
│   ├── 05-discussao.tex
│   ├── 06-conclusao.tex
│   └── 07-disponibilidade.tex
├── figures/                  # 7 PNGs copiados do projeto de análise
│   ├── bytes_over_time.png
│   ├── packet_size_histogram.png
│   ├── packets_over_time.png
│   ├── protocols_top.png
│   ├── top_dst_ips.png
│   ├── top_dst_ports.png
│   └── top_src_ips.png
├── .gitignore
└── README.md
```

## Como compilar no Overleaf

1. Crie um novo projeto no Overleaf via **New Project → Upload Project**.
2. Compacte o conteúdo desta pasta em um `.zip`:

   ```bash
   cd /home/andre/Documents/CIC-IDS-2017/projects
   zip -r paper-eda-cic-ids2017-pcap.zip paper-eda-cic-ids2017-pcap
   ```

3. Faça o *upload* do `.zip`.
4. No Overleaf, defina o **Main document** como `main.tex` (Menu → Settings).
5. Compilador recomendado: **pdfLaTeX**.
6. Clique em **Recompile**.

## Como compilar localmente (opcional)

Se houver TeX Live instalado:

```bash
cd paper-eda-cic-ids2017-pcap
pdflatex main
bibtex main
pdflatex main
pdflatex main
```

A repetição é necessária para fixar referências cruzadas e bibliografia.

## Notas sobre BibTeX

- O `main.tex` usa `\bibliographystyle{IEEEtran}`. O Overleaf já tem
  `IEEEtran.bst` pré-instalado.
- Caso queira evitar a dependência de `IEEEtran.bst`, troque por
  `\bibliographystyle{ieeetr}` (inclusa no TeX Live padrão) ou por
  `plain`/`unsrt`.

## Onde colocar conteúdo novo

- **Texto de seções:** edite os arquivos em [sections/](sections/).
  Cada seção é independente e é incluída pelo `main.tex` via `\input{...}`.
- **Figuras:** coloque novos `.png`/`.pdf` em [figures/](figures/) e
  referencie pelo nome (sem o caminho), por exemplo
  `\includegraphics{minha_figura.png}` — o `\graphicspath` em
  `main.tex` já aponta para `figures/`.
- **Referências:** adicione entradas BibTeX em
  [references.bib](references.bib) e cite no texto via `\cite{chave}`.

## Idioma

O texto está integralmente em **português do Brasil**. O `main.tex`
carrega `\usepackage[brazil]{babel}`.

## Status atual

- ✅ Estrutura IEEE conference adaptada.
- ✅ Texto-modelo do template removido por completo.
- ✅ Seções principais escritas em PT-BR a partir do material do projeto
  de análise [eda-cic-ids2017-pcap](https://github.com/AndreRibeir0/eda-cic-ids2017-pcap).
- ✅ 7 figuras inseridas com *captions* descritivas.
- ✅ Tabela de estatísticas descritivas do tamanho dos pacotes incluída
  com dados reais da execução em modo amostra.
- ✅ Bloco de autoria preenchido com dados oficiais (André Lucas Ribeiro,
  Universidade do Vale do Itajaí, Mestrado em Computação Aplicada).
- ✅ Referências em `references.bib` com datas de acesso e anos
  preenchidos.
- ✅ Marcadores `% TODO` em comentários LaTeX (não aparecem no PDF)
  registram pontos a desenvolver após execução em modo `full` do
  *script* de análise.
- ⚠️ Os resultados refletem **apenas o modo amostra** (~96.810 pacotes
  do início da janela). A execução em modo `full` ainda precisa ser
  rodada e as figuras atualizadas.
