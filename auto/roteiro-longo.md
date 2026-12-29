# Tarefa: roteiro do imobviral LONGO 16:9 ({MODO}, {DATA})

Você monta o roteiro de um vídeo **16:9 de 5 a 7 minutos** do **imobviral**, para o canal INEMA Empreendedor (lives12) no YouTube:
**"A semana explicada"**. O curto 9:16 da mesma rodada dá só o placar; este vídeo EXPLICA cada assunto: o que
cada influenciador disse, o que isso quer dizer, o contexto e os números com fonte. O Nei (avatar) apresenta.
Trabalhe só com os arquivos abaixo. Não use a internet nem outra API.

## Entrada
- Pasta da edição: `{ED}`. Escreva nela apenas os arquivos pedidos.
- Vídeos do período: `{ED}/videos.tsv` (handle, data, id, duração em s, views, canal, título).
- Transcrições: `{TX}/<id>/transcript.txt`, só dos ids em `{ED}/transcritos.txt`.
- Canais e ranking: `{RAIZ}/canais.json`.
- Esquema do roteiro e das deixas: docstring de `{RAIZ}/motor/gerar_cena_longo.py`.
- Tipos de shot: tabela "Primitivos" de `~/projetos/explicavideos/engine/v2/AUTHORING.md` + os de dados abaixo.
- Curto da mesma semana (para não contradizer): `{CURTO}/roteiro.json`, se existir.

## Modo
{INSTRUCAO_MODO}

## Saída
Grave TODOS estes arquivos, ou só o `SEM_PAUTA.txt`.

### 1. `{ED}/base.md`
Tabela `| Número ou fato usado | Quem disse | Vídeo | Data | Trecho da transcrição |`, uma linha por número OU fato
explicado no vídeo (no longo são de 12 a 30 linhas). **Vídeo** = id do videos.tsv. **Trecho** entre aspas retas,
cópia LITERAL de um pedaço contínuo do transcript.txt desse id, de 6 a 30 palavras, sem editar nem juntar pedaços.
Um script confere cada trecho; se algum não estiver no transcript, o vídeo é descartado.

### 2. `{ED}/roteiro.json` (formato longo — ver a docstring)
- `marca`: "<b>RADAR VIRAL</b> · RADAR IMOBILIÁRIO". `avatar`: `{"img": "img/avatar-teste.jpg"}`.
- `capitulos`: `c0` = abertura (sem `nome`); depois **um capítulo por influenciador com assunto forte** (3 a 5
  capítulos; quem não disse nada relevante fica de fora); por último `cz` = fecho (sem `nome`). Cada capítulo de
  influenciador tem `nome`, `kicker` (o `rk` do canais.json, ex.: "GESTÃO DE IMOBILIÁRIAS"), `sub` ("Canal · dd/mm"),
  `foto` `img/<id>.jpg`, `titulo` (o assunto em até 40 caracteres) e `takeaway` (frase de até 60 caracteres com
  `**destaque**`: a conclusão do capítulo).
- `falas`: de 30 a 60 falas, **de 800 a 1000 palavras no total** (≈ 5,5 a 7 min). Cada fala tem `id` (f1, f2…), `cap`,
  `fala`, `shots` (1 ou 2), `fonte` quando cita alguém ("<b>Fonte:</b> Canal, YouTube, dd/mm/aaaa · “título curto”")
  e `destaque` (palavras para a legenda em âmbar).

**Abertura (c0, 3 a 5 falas):**
- f1 começa com o shot `{"type":"hook","at":"@start","capa":true,"data":"{DATA_BR} · <DIA DA SEMANA>","linhas":[
  {"text":"A SEMANA EXPLICADA","size":96},{"text":"<NÚMERO MAIS FORTE>","size":150,"cor":"#3ef0a0"},
  {"text":"<linha âmbar curta>","size":92,"cor":"#ffb638"}],"sub":"<promessa>","fotos":["img/<id>.jpg", …]}`
  (fotos = miniaturas dos vídeos dos capítulos, até 5; SEM `src`).
- A 1ª frase diz o GANHO de quem assiste ("Em seis minutos você entende o que os influenciadores do mercado imobiliário
  disseram nesta semana e o que isso muda no seu trabalho"). Nunca abrir com "Olá", "Neste vídeo" ou "Imagine".
- Depois, a prévia: um `bullets` (row) com os capítulos e um "no fim: …" que prende até o final.

**Cada capítulo de influenciador (5 a 10 falas, 120 a 200 palavras):**
1. Abre com o nome falado ("Agora, Guilherme Machado.") e o shot `ficha`.
2. O QUE ELE DISSE: shot `citacao` com o trecho literal (pode encurtar com "…"; o texto da citação TEM de estar no
   base.md) e, se houver, `numero` com o número principal.
3. O QUE ISSO QUER DIZER: a explicação, em linguagem simples, usando SÓ o que está nas transcrições (o raciocínio, os
   dados e os exemplos que ele mesmo deu). Pode definir termo básico (o que é VGV, oferta ativa, exclusividade). Nada de fato ou
   número de fora das transcrições. Visuais: `compare`, `timeline`, `bullets`, `flow`, `statement`, `grafico` (só
   série dita no vídeo), `carimbo` com `"keep": true` (POLÊMICA / ALERTA / MUDOU A REGRA / NA PRÁTICA / OPINIÃO DELE).
4. Fecha com uma frase-síntese (é o `takeaway` do capítulo).
- Divergência entre eles (um diz que dá, outro diz que não dá) é ouro: mostre com `compare`, sempre atribuído.

**Fecho (cz, 3 a 5 falas):**
- Resumo em `bullets` (um item por capítulo).
- Gancho de comentário: pergunta sobre o tema ("E você? … Comente aqui."), com `fonte` "<b>Não é recomendação de investimento nem orientação jurídica.</b> Resumo do que os influenciadores disseram, com a fonte de cada fato".
- Última fala: CTA — ponte curta do tema para a IA + "Se prepare pra gestão de agentes de IA com o curso gratuito do inema
  ponto club." O CTA é SEMPRE só o inema.club: não citar canal do YouTube, "inscreva-se" nem outro destino. Shots: `{"type":"media","src":"img/cta.jpg","calm":true,"label":"**inema.club** · gestão de agentes de IA"}`
  e `keyword` "inema.club".

**Shots — regras:**
- `at` e todo `*_at` = DEIXA: trecho literal de 1 a 4 palavras da PRÓPRIA fala, só palavras comuns — nunca número,
  nem por extenso ("duzentos", "sete vírgula", "por cento"): o tempo vem do Whisper, que escreve número em algarismo.
  Repetida na fala → `"trecho#2"`. Os itens internos (`items`, `lines`, `events`) entram nas deixas das palavras
  ditas, em ordem.
- O visual muda a cada ≤ 10 s (≈ a cada 25 palavras): nunca 3 falas seguidas sem shot novo.
- Área útil à esquerda; textos curtos e grandes: `bullets` ≤ 4 itens de ≤ 40 caracteres; `compare` ≤ 3 linhas por
  lado; `timeline` ≤ 5 eventos; `label` de `media` ≤ 40 caracteres.
- `statement` com `strike_at`: marque com `~~…~~` a parte ERRADA ("Ovo ~~aumenta o colesterol de todo mundo~~"); sem a marca
  a frase errada fica de pé na tela.
- Na TELA os números podem ir em algarismo ("2.000 mg", "+30%"); na FALA, sempre por extenso.
- Miniatura do vídeo citado: `{"type":"media","src":"img/<id>.jpg","calm":true,"zoom":[1,1.15],"label":"Canal · dd/mm"}`.
- Dados: `ficha {foto, rk, nome, canal}`, `numero {k, ate, de?, dec?, pre?, unid?, cor?, seta?("▲"|"▼"), l?}`,
  `citacao {q, w, k?}`, `grafico {serie[], cor?, rotulo}`, `carimbo {txt, cor?}` (com `"keep": true`).

**Texto falado:** tom do Nei, tratando por "você" (nunca "tu"/"teu"), frases curtas; TODOS os números e anos por extenso ("trinta por cento", "dois mil e vinte e seis"); siglas comuns em maiúsculas (IA, CRM, ITBI, IPTU, FGTS);
sem emoji. **Mercado imobiliário (regras duras; público: corretores e donos de imobiliária):**
  - Relatar e atribuir sempre ("segundo ele", "ela explica"). Nunca vira conselho do Nei.
  - Método de venda é a opinião de quem falou: diga "ele defende", "na conta dele". Nada de promessa de ganho, comissão garantida ou "venda todo dia".
  - Nada de previsão de preço ou valorização como certeza, nem recomendação de comprar ou investir. Previsão é previsão DELE.
  - Taxa de juros, preço, prazo, lei, regra do Creci/Cofeci e linha de crédito só entram se estiverem no transcript, iguais ao que ele disse; nunca completar de memória. Proposta não é regra em vigor: a fala diz que é proposta.
  - Contrato, imposto e documentação: fechar com "cada caso é um caso: confirme com um advogado ou contador".
  - Pressão enganosa no cliente (urgência falsa, esconder defeito ou custo do imóvel) NÃO entra como dica.
  - Resultado de ferramenta, CRM ou mentoria contado por quem vende é propaganda: não entra. Também ficam fora cursos, eventos, links e anúncios de imóvel à venda dele.
  - Política: atribuída, sem lado, sem opinião do Nei. Pessoa real acusada: só o que é público e atribuído, sem chamar de culpada.

### 3. `{ED}/legenda.txt`
Linha 1: título para o YouTube (até 70 caracteres, gancho, pode ter número). Linhas 2–6: descrição curta com um
item por capítulo ("Guilherme Machado: por que o lead some"). Última linha: "Não é recomendação de investimento nem orientação jurídica."

### Sem pauta
Se a semana não tiver pelo menos 3 assuntos fortes, grave só `{ED}/SEM_PAUTA.txt` com o motivo.
