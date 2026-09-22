# GPT-6 Sol & Luna — Observatório INEMA

Pesquisa do lançamento de 22/09/2026, comparações e planejamento de integração.

**[Abrir guia e simulador](https://inematds.github.io/gpt6-sol-luna/guia/)**

![Capa GPT-6 Sol e Luna](capa/capa.png)

## Entregas

- Análise em português com 11 referências oficiais e recomendações INEMA identificadas.
- Gráfico de preços e três avaliações selecionáveis, com esforço e metodologia.
- Calculadora de texto: entrada comum, leitura/gravação de cache, contexto longo, modalidade e roteamento/revisão.
- Gerador local de JSON para Responses; não envia requisições.
- Plano para atendimento, busca, bots, conteúdo, WebMCP e mídia.
- Dados editáveis em `data/research.json` e exportações CSV.

## Executar

```sh
python3 -m http.server 8080
# http://localhost:8080/guia/
node scripts/verify.mjs
```

HTML/CSS/JavaScript sem build ou dependências de runtime. Fontes Google têm fallback local. Nenhuma chave de API é necessária. O conteúdo de `data/research.json` também está embutido no HTML para funcionar sem fetch; o verificador acusa divergências.

## Limites

Os benchmarks são publicados pela OpenAI, não reproduzidos neste projeto. O simulador estima custo de tokens; não mede qualidade nem latência, nem inclui ferramentas e mídia. Exemplos de API foram revisados contra documentação, mas não executados com uma chave. Nenhuma integração de produção foi ativada.

Capa gerada na ferramenta de imagem embutida do Codex, com pedido de GPT Image 2.5; o retorno e os metadados não expõem a subversão. Não é possível certificar 2.5. Prompt e proveniência em [docs/imagem.md](docs/imagem.md).

Versão: **1.0.0**. Pesquisa consultada em **2026-09-22**.
