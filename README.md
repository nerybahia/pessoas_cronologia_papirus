# Pessoas e Genealogia Cronológica (Projeto Papiros)

## Visão Geral

Este subprojeto reúne personagens bíblicos, genealogias e relações cronológicas mapeadas para uso em estudos, aplicações de linha do tempo e análise de redes de personagens bíblicos.

A estrutura inclui dois arquivos principais:

- `dados.json`: registro de personagens com identificação e descrição.
- `dados_relacoes.json`: relações entre personagens, incluindo vínculos parentais e conexões cronológicas.

## Estatísticas do dataset

- `dados.json`: 3.064 registros.
- `dados_relacoes.json`: 1.887 relações.

## Estrutura dos arquivos

### `dados.json`

Cada registro contém:

- `id`: identificador numérico único do personagem.
- `referencia`: nome do personagem ou título da entidade.
- `texto_pt`: descrição contextual ou identificação em português.

Exemplo:

```json
{
  "id": 11659,
  "referencia": "john",
  "texto_pt": "João (Batizou Jesus)"
}
```

### `dados_relacoes.json`

Cada registro contém:

- `id`: identificador numérico único da relação.
- `referencia`: relação entre dois IDs no formato `A -> B`.
- `texto_pt`: tipo de relação, por exemplo `parent`.

Exemplo:

```json
{
  "id": 1,
  "referencia": "10116 -> 10826",
  "texto_pt": "parent"
}
```

## Uso recomendado

### Python

```python
import json
with open('pessoas_cronologia_papirus/dados.json', 'r', encoding='utf-8') as f:
    pessoas = json.load(f)
with open('pessoas_cronologia_papirus/dados_relacoes.json', 'r', encoding='utf-8') as f:
    relacoes = json.load(f)

# Buscar personagem pelo nome
p = next((item for item in pessoas if item['referencia'].lower() == 'john'), None)
print(p)

# Buscar relações de um personagem por ID
id_alvo = 10116
relations = [r for r in relacoes if r['referencia'].startswith(f'{id_alvo} ->') or r['referencia'].endswith(f'-> {id_alvo}')]
print(len(relations))
```

### JavaScript / Node.js

```js
import fs from 'fs';
const pessoas = JSON.parse(fs.readFileSync('pessoas_cronologia_papirus/dados.json', 'utf-8'));
const relacoes = JSON.parse(fs.readFileSync('pessoas_cronologia_papirus/dados_relacoes.json', 'utf-8'));

const pessoa = pessoas.find(item => item.referencia.toLowerCase() === 'john');
console.log(pessoa);

const idAlvo = '10116';
const relations = relacoes.filter(r => r.referencia.startsWith(`${idAlvo} ->`) || r.referencia.endsWith(`-> ${idAlvo}`));
console.log(relations.length);
```

## Observações

- `dados.json` e `dados_relacoes.json` são complementares: o primeiro descreve personagens, o segundo descreve vínculos.
- A identificação de `referencia` em relações segue o padrão `origem -> destino`.
- Para uso em visualizações, converta os IDs em nomes usando `dados.json`.

## Contribuições

Melhorias nas descrições, na estrutura de relações e na cobertura de personagens são bem-vindas. Abra uma issue ou envie um Pull Request para contribuir.

## Licença

Consulte os termos do repositório principal antes de redistribuir ou publicar o conteúdo.
