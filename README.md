# Desperta Brasil

Portal de notícias sobre a Câmara dos Deputados em linguagem simples. Um coletor busca votações, projetos e
eventos na API de Dados Abertos da Câmara; o sistema escreve as notícias só com os dados oficiais (frases prontas,
sem inventar número, nome ou data); a equipe revisa numa área administrativa; e o portal mostra cada notícia com a
fonte oficial, o resultado da votação e o que a Câmara não informou.

- **Grupo:** Lucas Lacerda Freire, Rhuan Santos Wolfgramm e Caio Henrique de Oliveira.
- **Back-end:** Python, Flask (Application Factory e Blueprints), Flask-SQLAlchemy e Flask-Migrate, SQLite.
- **Front-end:** Vue 3, Vite, Axios, Vue Router e Tailwind CSS (pasta `frontend/`).
- **Código:** https://github.com/LucasLacerda1/Desperta_Brasil

## Rodar o projeto do zero

Precisa de **Python 3.10 ou mais novo** e **Node.js 20.19 ou mais novo** (testado com Python 3.14 e Node 22).
A IA (PyTorch e os modelos de linguagem) é opcional: o portal, a área da equipe e os testes funcionam sem ela.

**1. Back-end (API Flask)**, na pasta do projeto:

```bash
python3 -m venv .venv              # Windows: py -m venv .venv
source .venv/bin/activate          # Windows (PowerShell): .venv\Scripts\Activate.ps1
pip install -e ".[dev,test]"
cp .env.example .env               # Windows: copy .env.example .env
flask db upgrade                   # cria ou atualiza o banco em instance/desperta.db
flask run                          # API em http://localhost:5000/api/health
```

**2. Site (Vue)**, em outro terminal:

```bash
cd frontend
npm install
npm run dev                        # site em http://localhost:5173
```

O Vite repassa as chamadas `/api` para o Flask na porta 5000, então os dois precisam estar rodando.

No Windows, se o PowerShell não deixar rodar o `Activate.ps1`, rode antes
`Set-ExecutionPolicy -Scope Process Bypass`; no Prompt de Comando (cmd), ative com `.venv\Scripts\activate.bat`.

**3. Dados da Câmara:** `flask db upgrade` cria o banco vazio; `flask coletar base` seguido de
`flask coletar horaria` busca os dados atuais na API da Câmara (precisa de internet). A faixa amarela do site
avisa quando a última coleta tem mais de 6 horas (RNF05).

**4. Área da equipe** (http://localhost:5173/equipe): crie o primeiro admin com `flask equipe criar-admin`, na
pasta do projeto e com o `.venv` ativo, e entre com o e-mail e a senha escolhidos.

**5. Testes e estilo:**

```bash
pytest                             # testes automatizados (os de IA são pulados sem o PyTorch)
flake8 desperta tests              # verificação de estilo
```

### Onde está cada parte

| Pasta | O que tem |
|---|---|
| `desperta/__init__.py` | `create_app()`: a fábrica da aplicação |
| `desperta/ext/` | Extensões ligadas com `init_app` (banco, CORS, erros, limite de requisições, comandos) |
| `desperta/<domínio>/` | Um pacote por domínio, cada um com `models.py`, `routes.py` (Blueprint, só HTTP) e `services.py` (regras) |
| `desperta/coletor/` | Coleta na API da Câmara (paginação, novas tentativas, upsert pelo id) |
| `desperta/ia/` | Trechos, busca (palavras e vetores) e escrita dos rascunhos |
| `migrations/` | Migrações do banco (Flask-Migrate) |
| `tests/` | Testes com pytest (banco em memória) |
| `frontend/` | Site em Vue 3 + Tailwind CSS (ver `frontend/README.md`) |

## Instalação completa (com a IA)

Todas as dependências estão no `pyproject.toml`, e o `invoke install` instala tudo o que o projeto usa hoje (desenvolvimento, testes, IA, `ver-banco` e scripts de análise):

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install invoke
invoke install          # = pip install -e ".[tudo]"
cp .env.example .env
```

- **O PyTorch é escolhido antes**, porque o `pyproject.toml` não sabe qual placa o PC tem. Sem isso, o `pip` baixa a versão padrão, que funciona em qualquer PC, mas é bem maior. Rode **um** destes comandos antes do `invoke install` (ver também a seção RAG):

  ```bash
  pip install torch --index-url https://download.pytorch.org/whl/cpu      # sem placa NVIDIA (cerca de 1,3 GB no .venv)
  pip install "torch==2.15.0+cu132" --index-url https://download.pytorch.org/whl/cu132 --extra-index-url https://pypi.org/simple   # RTX 4050 do PC do Lucas
  ```

- `invoke install --leve` instala só desenvolvimento e testes, sem o PyTorch. Os testes de IA são pulados.
- A voz (`.[voz]`, Whisper e Piper) fica de fora até a Fase 5.

| Grupo (`pip install -e ".[grupo]"`) | Pacotes | Para quê |
|---|---|---|
| (sempre) | Flask, Flask-SQLAlchemy, Flask-Migrate, Flask-CORS, python-dotenv, requests, snowballstemmer (BSD-3); `tzdata` só no Windows | API, banco, coletor e busca pela raiz das palavras |
| `dev` | ipython, flask-shell-ipython, Flask-DebugToolbar, invoke, black, flake8 | Desenvolvimento |
| `test` | pytest, pytest-cov, pytest-flask | Testes |
| `ia` | torch, transformers, sqlite-vec, numpy | RAG, rascunhos e análises da RoBERTaLexPT |
| `ver` | datasette, datasette-template-sql | `invoke ver-banco` |
| `analise` | pymupdf (AGPL-3.0), snowballstemmer | Leitura dos PDFs das PECs e medição da busca |
| `voz` | faster-whisper, piper-tts | Fase 5 |
| `tudo` | `dev`, `test`, `ia`, `ver` e `analise` | `invoke install` |

## Comandos do dia a dia (Invoke)

```bash
invoke migrate  # cria ou atualiza o banco em instance/desperta.db (flask db upgrade)
invoke run      # API em http://localhost:5000/api/health
invoke test     # testes automatizados
invoke lint     # verificacao de estilo
```

`invoke initdb` (`flask init-db`) cria o banco sem migrações e serve só para desenvolvimento e testes. `flask drop-db` apaga todas as tabelas.

Toda mudança no esquema é uma migração: `flask db migrate -m "descricao"`, revisão do arquivo gerado e `flask db upgrade`.

## Coleta de dados

```bash
flask coletar base                 # legislaturas, partidos, deputados, órgãos e temas (rodar primeiro)
flask coletar horaria              # votações e eventos (ontem e hoje) e proposições (hoje), com limite de 20 minutos
flask coletar proposicoes --inicio 2025-01-01 --fim 2025-03-31 --sigla-tipo PEC
flask coletar relatorio            # colunas que falharam, textos vazios e instabilidade da API
invoke coletar --rotina=semanal    # o mesmo pelo Invoke
```

Carga de validação (amostra da decisão 12.2), que não morre se a sessão fechar:

```bash
nohup invoke carga-validacao > instance/carga.log 2>&1 &
```

### Agendamento (RF02)

As rotinas rodam sozinhas por timers de usuário do `systemd`. Cada timer chama `flask coletar agendada <rotina>`, que faz a coleta e, sob a mesma trava, indexa o que mudou (`flask ia indexar`) e escreve os rascunhos novos (`flask ia gerar-novos`).

| Rotina | Quando | Se outra coleta estiver rodando | PC desligado na hora |
|---|---|---|---|
| `horaria` | de hora em hora, no minuto 5 | não roda (fica para a hora seguinte) | não recupera |
| `diaria` | todo dia, 3h30 | espera até 3 horas | roda quando o PC ligar |
| `semanal` | domingo, 4h30 | espera até 3 horas | roda quando o PC ligar |
| `mensal` | dia 1, 5h30 | espera até 3 horas | roda quando o PC ligar |

```bash
invoke agendar        # grava os arquivos em ~/.config/systemd/user e liga os 4 timers
invoke agenda         # próximas execuções
invoke desagendar     # desliga os timers (a coleta em andamento continua até o fim)
tail -f instance/agendador.log                        # o que cada execução fez
flask coletar agendada horaria --sem-ia               # o mesmo à mão, só a coleta
python scripts/agendador/agendador.py mostrar         # os arquivos do systemd, sem instalar
```

Os caminhos dos arquivos do `systemd` vêm da pasta do projeto e do Python do `.venv`, então o mesmo comando serve no servidor (21.4). Os timers de usuário só rodam com o usuário logado; para rodar sem login (servidor), use `loginctl enable-linger <usuario>`. Sem a RoBERTaLexPT (pendrive fora), a coleta e os rascunhos continuam, só com a busca por palavras, e a indexação fica para a próxima vez (21.3).

Só roda uma coleta por vez: a trava fica em `instance/coletor.lock`. Quem encontra a trava não roda e grava um aviso em `log_sistema`. Trava de um processo que não existe mais, ou com mais de 6 horas, é considerada abandonada: é removida, com um aviso no log.

Cada coleta grava uma linha em `coleta` e os erros em `log_sistema`. Um registro com problema não derruba a coleta: ela termina como `parcial`.

## RAG (Fase 3)

A RoBERTaLexPT e o e5 (`intfloat/multilingual-e5-base`, licença MIT, decisão 25.10) rodam só neste módulo; a API Flask não carrega nenhum dos dois. As dependências de IA já vêm no `invoke install`; o PyTorch certo para a placa é instalado antes:

```bash
# Com a RTX 4050 do PC do Lucas (driver 595, CUDA 13.2); o .venv fica com cerca de 5,7 GB.
# Com outra placa NVIDIA, use o comando que https://pytorch.org/get-started/locally/ indicar para o seu driver.
pip install "torch==2.15.0+cu132" --index-url https://download.pytorch.org/whl/cu132 --extra-index-url https://pypi.org/simple
# Sem placa da NVIDIA; o .venv fica com cerca de 1,3 GB
pip install torch --index-url https://download.pytorch.org/whl/cpu
invoke install                     # ou só a IA: pip install -e ".[ia]"
```

```bash
flask ia baixar-modelo             # baixa a RoBERTaLexPT uma vez para ROBERTA_DIR (cerca de 500 MB)
flask ia baixar-modelo --modelo e5 # baixa o e5 uma vez para E5_DIR (cerca de 1,1 GB)
flask ia mover-roberta --para /media/<usuario>/DESPERTA/roberta-lexpt-base   # copia e confere; não apaga a antiga
flask ia indexar                   # trechos e embeddings do que é novo ou mudou, para os dois modelos; pode parar e rodar de novo
flask ia indexar --modelo e5       # só um dos modelos (roberta ou e5)
flask ia indexar --tipo votacao    # só um tipo; --limite 500 para no máximo 500 trechos novos
flask ia buscar "reforma tributária" --tipo proposicao --inicio 2025-01-01 --fim 2025-12-31
flask ia buscar "piso dos professores" --modelo roberta   # padrão: o modelo de RAG_MODELO (e5)
flask ia medir-busca               # acertos de cada modo nas consultas de tests/dados/consultas_busca.json
flask ia reconstruir               # refaz os índices (um vetorial por modelo) a partir de trecho_rag
flask ia gerar nova 2459654        # rascunho de uma proposição nova; também: situacao <id> e votacao <id>
flask ia gerar-novos --simular     # o que seria gerado com os fatos dos últimos dias, sem gravar nada
flask ia gerar-novos               # um rascunho para cada fato novo; --dias 7, --limite 50, --refazer-erros
```

O `.env.example` já vem com `HF_HUB_OFFLINE=1` (o modelo roda sem internet; o `baixar-modelo` liga a internet só para ele) e com `HF_HOME=instance/cache/huggingface`, para que nada da Hugging Face fique fora da pasta do projeto. Sem as dependências de IA, os testes de `tests/test_ia.py` são pulados. Depois de cada coleta, rode `flask ia indexar`.

A RoBERTaLexPT-base fica em `ROBERTA_DIR`, numa pasta simples, sem os links do cache do Hugging Face. O e5 fica em `E5_DIR` (padrão: `instance/modelos/multilingual-e5-base`), no disco do PC. Sem a pasta de um deles (o pendrive desconectado, no caso da RoBERTa), `indexar` indexa só o outro, e `buscar` e `medir-busca` com esse modelo param com uma mensagem clara e um aviso no log. Sem o modelo de `RAG_MODELO`, `gerar` usa só a busca por palavras. O coletor, a API e os testes não dependem de nenhum dos dois.

**Dois modelos lado a lado (decisão 25.10):** cada modelo tem os seus trechos em `trecho_rag` (o mesmo texto, com `modelo_embedding` diferente) e o seu índice vetorial: `vec_trecho` para a RoBERTaLexPT e `vec_trecho_e5` para o e5. A escrita dos rascunhos usa o modelo de `RAG_MODELO` (padrão: `e5`, a busca "raiz das palavras + e5", que acertou mais nas notas do grupo). Os modos de busca são os mesmos para os dois; o modelo decide quais trechos e qual índice entram.

`IA_DISPOSITIVO` escolhe onde o modelo roda: `auto` (a placa NVIDIA se existir, senão o processador), `cuda` (para com erro sem a placa) ou `cpu`. O dispositivo de cada execução fica em `log_sistema`.

A busca é híbrida: junta o índice vetorial do modelo e o de palavras (`trecho_fts_raiz`, só com os trechos do mesmo modelo) por Reciprocal Rank Fusion. O modo `hibrida_peso` faz o mesmo com a lista vetorial pesando `RAG_PESO_VETOR` (padrão: 0,5). Os índices não são modelos SQLAlchemy nem contam entre as 32 tabelas. Só as tramitações dos últimos `RAG_TRAMITACAO_DIAS` dias (padrão: 90) viram trecho.

Em `tests/dados/consultas_busca.json`, cada consulta pode ter a lista `fora_do_assunto`, com as proposições marcadas à mão, e o `medir-busca` conta quantas aparecem nos 8 primeiros.

As notícias são escritas pelo `GERADOR` (padrão: `frases`). O `GeradorFrases` usa frases prontas, sem IA: todo número, nome e data vem dos registros do banco. Votação de requerimento ou de redação final não vira "Câmara aprova projeto". Toda notícia entra como `rascunho`, e cada execução grava `geracao_ia`, mesmo com erro. Proposição sem tema da Câmara vira notícia no tema especial 0, "Sem tema informado pela Câmara", e o texto diz isso (decisão 25.6).

O `gerar-novos` (item 4 da 22.10) procura os fatos dos últimos `GERACAO_JANELA_DIAS` dias (padrão: 3) e escreve um rascunho para cada: toda votação, no Plenário ou em comissão, que afeta um tipo acompanhado; toda mudança de situação depois do dia da apresentação; e toda proposição nova dos tipos acompanhados. Votações vêm primeiro. Ele pula o que já tem geração (inclusive notícia rejeitada pela equipe e geração com erro, que só volta com `--refazer-erros`) e o que ainda está pendente na coleta, que entra na próxima execução. Rodar de novo não duplica nada, e cada execução deixa um resumo em `log_sistema` (`acao = gerar_novos`). Rode depois da coleta e do `flask ia indexar`; `invoke gerar-novos` faz o mesmo.

## Análise da PEC com a Roberta original (estudo, fora do portal)

```bash
python scripts/analise_pec/rodar.py --rodada base        # cada frase lida sozinha
python scripts/analise_pec/rodar.py --rodada encadeada   # leitura encadeada (docs/LEITURA_ENCADEADA.md)
python scripts/analise_pec/rodar.py --rodada contexto    # + contexto inicial
python scripts/analise_pec/rodar.py --rodada planta      # + bloco da planta (leitura prévia)
python scripts/analise_pec/rodar.py --rodada controle --camadas nada --sementes 5
python scripts/analise_pec/rodar.py --rodada votacao --leituras 1000   # média de 1.000 leituras com dropout ligado
python scripts/analise_pec/rodar.py --rodada rag        # contexto = trechos de outras proposições achados pela busca híbrida
python scripts/analise_pec/rodar.py --rodada rag --whitening   # qualquer rodada pode comparar os vetores depois do whitening (calculado sobre os trechos do RAG)
python scripts/analise_pec/repeticoes.py --vezes 1000          # as rodadas repetidas com dropout: média e intervalo de 95% (cerca de 6 h na RTX 4050; --continuar retoma)
python scripts/analise_pec/repeticoes.py --vezes 1000 --consenso lucas caio rhuan   # idem, com nota também contra as frases de pelo menos 2 dos 3 (--minimo)
invoke analise-pec --rodada base                         # o mesmo pelo Invoke
python scripts/analise_pec/experimentos.py               # grade: camadas x leituras x centralização x métodos, com correlações
```

Lê `instance/analise_pec/` (frases, planta e as interpretações `interpretacao_<PEC>_<nome>.json`), usa a RoBERTaLexPT de `ROBERTA_DIR` e grava `resultado.json` e `relatorio.md` em `instance/analise_pec/rodadas/<data>_<rodada>/`. Não treina nada e não grava no banco. As notas dos testes ficam em `scripts/analise_pec/avaliacao.py`, testadas sem o modelo em `tests/test_analise_pec.py`.

**Texto limpo de um PDF da Câmara** (PyMuPDF, grupo `analise`): tira o carimbo lateral, o rodapé das assinaturas, o número da página e as páginas do autenticador; as notas de rodapé saem separadas.

```bash
python scripts/analise_pec/extrair_pdf.py instance/analise_pec/PEC_319_2004.pdf --saida texto.txt
```

**Julgamento da busca** (o gabarito das 20 consultas pelas notas do grupo, em `instance/analise_busca/`):

```bash
python scripts/analise_busca/julgamento.py montar     # formulário em branco (os 8 primeiros de cada modo, sem dizer de qual)
python scripts/analise_busca/julgamento.py medir      # nota de cada modo com os julgamentos de cada pessoa
python scripts/analise_busca/experimento.py           # variações (raiz, vetor, whitening, pesos do RRF) contra os julgamentos
```

Os dois usam o modelo de `RAG_MODELO` (`--modelo roberta` ou `e5` para escolher) e só leem o banco.

## Verificação e testes de persistência do banco

```bash
flask banco verificar --relatorio instance/verificacao-banco.md            # só lê: estrutura, integridade e coerência
flask banco testar-persistencia --relatorio instance/persistencia.md       # grava e relê numa cópia; o banco original não muda
invoke verificar-banco                                                     # o mesmo pelo Invoke
invoke testar-persistencia
```

A verificação confere integridade do arquivo, chaves estrangeiras, as 32 tabelas, a versão do esquema, o modo WAL, os votos gravados contra o placar escrito pela Câmara, as referências sem FK (`trecho_rag`, `noticia_fonte`), os índices de busca, os embeddings, as datas de início e fim, os hashes e as coletas interrompidas.

Os testes de persistência rodam numa cópia, feita pelo backup do SQLite: ida e volta (gravar, fechar, reabrir e ler igual), upsert sem duplicar com dados reais, atualização no lugar, erro num registro sem derrubar os outros, restrições e cascata. A cópia é apagada no fim, a não ser com `--manter-copia`.

## Ver o banco no navegador (só desenvolvimento)

O Datasette (licença Apache 2.0) abre o banco no navegador, em **modo só leitura**: dá para navegar por todas as tabelas, filtrar, ordenar e rodar consultas `SELECT`. Não faz parte do portal.

```bash
pip install -e ".[ver]"                                   # uma vez
invoke ver-banco                                          # abre http://127.0.0.1:8001 com instance/desperta.db
invoke ver-banco --banco instance/desperta-amostra.db     # a amostra de 15 MB
```

A **visão geral** (`http://127.0.0.1:8001/visao-geral`) mostra numa página só os números principais, o período dos dados, as proposições por tipo e tema, a situação das votações, o que a Câmara não informou, as coletas e os erros do log; cada número é consultado na hora, pelo complemento `datasette-template-sql`. A página fica em `scripts/ver_banco/templates/pages/visao-geral.html`.

A página do banco tem um menu com **busca rápida** (proposição e votação pelo id, deputado pelo nome, palavra na ementa ou no despacho e palavras no que a Roberta lê), as **tabelas agrupadas por assunto** e **15 consultas prontas** (contagem das tabelas, votações só com o placar, situação das votações, placar por partido, uma proposição completa, votações de uma proposição, votos de um deputado, proposições por tema, campos não informados pela Câmara, pendentes, últimas coletas, erros do log, o que a Roberta lê e uma amostra do índice vetorial). Nas tabelas, os ids ligados aparecem com o nome (deputado, partido, órgão, tema), há filtros rápidos no topo, a ordem padrão é do mais recente e as colunas principais têm explicação. A configuração é montada por `scripts/ver_banco/montar_metadata.py`, que o `invoke ver-banco` roda antes de abrir. Com a parte de IA instalada, a extensão sqlite-vec é carregada sozinha.

## Problema conhecido

`pytest --cov=desperta.coletor` falha dentro do SQLAlchemy (`TypeError` em `_cache_key_cy`). Use o comando oficial, `invoke test`, que mede com `--cov=desperta`.
