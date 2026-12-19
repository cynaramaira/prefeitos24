# Dança das Cadeiras dos Partidos em Pernambuco (Prefeitos)

Infográfico interativo desenvolvido por **Cynara Maíra** com auxílio de inteligência artificial para o portal **jamildo.com**.

![Prévia de Dança das Cadeiras dos Partidos em Pernambuco (Prefeitos)](./preview.png)

## Para que serve
Acompanha as migrações partidárias dos 184 prefeitos de Pernambuco desde as eleições de 2024 (70 transferências, 114 permanências e taxa de mudança de 38,0%).

## O que o leitor encontra e consegue fazer
Exibe o placar consolidado de entradas, saídas e saldo líquido por partido (destacando o crescimento do PSD), seguido pelos cards com fotos dos prefeitos e caixa de busca por prefeito, cidade ou partido.

## Acesso online
- **Visualização interativa (GitHub Pages):** https://cynaramaira.github.io/prefeitos24/

## Onde foi usado no jamildo.com
Identificado em **4 matérias** do portal (da mais recente para a mais antiga):
- [Mapa dos apoios: Raquel Lyra tem 78% dos prefeitos de Pernambuco, mas João atinge grandes cidades](https://jamildo.com/politica/mapa-dos-apoios-raquel-lyra-tem-78-dos-prefeitos-de-pernambuco-mas-joao-atinge-grandes-cidades.html) (2026-08-26)
- [Raquel Lyra filia ao PSD prefeito de partido aliado a João Campos e chega em 80 prefeituras na sigla](https://jamildo.com/politica/raquel-lyra-filia-ao-psd-prefeito-de-partido-aliado-a-joao-campos-e-chega-em-80-prefeituras-na-sigla.html) (2026-07-01)
- [Raquel Lyra capta prefeita do PSB de João Campos e filia Carol Jordão ao PSD](https://jamildo.com/politica/raquel-lyra-capta-prefeita-do-psb-de-joao-campos-e-filia-carol-jordao-ao-psd.html) (2026-06-05)
- [Raquel Lyra vai atrás do voto metropolitano com filiação de Mano Medeiros e Diego Cabral](https://jamildo.com/politica/raquel-lyra-vai-atras-do-voto-metropolitano-com-filiacao-de-mano-medeiros-e-diego-cabral.html) (2025-12-22)

## Como funciona por baixo dos panos
Painel estático em `index.html` (Tailwind CSS) conectado via PapaParse a uma planilha CSV no Google Sheets para atualização direta pela redação.

- **Tecnologias detectadas:** Tailwind CSS, PapaParse (CSV).
- **Arquivos principais:** `index.html`.

## Fonte dos dados
- Levantamento de filiações partidárias de prefeitos feito pelo jamildo.com.

---

> **Nota de transparência e automação:** O código deste repositório foi desenvolvido com auxílio de inteligência artificial como apoio à produção jornalística. Este `README.md` (incluindo a captura da prévia visual e o cruzamento com as matérias publicadas) foi gerado e padronizado de forma automatizada com o **Antigravity** a partir da leitura dos arquivos reais do repositório.
