# Tarefa: roteiro do imobviral ({MODO}, {DATA})

Você monta o roteiro de um vídeo 9:16 do **imobviral**: o que os influenciadores do mercado imobiliário no YouTube disseram (captação, venda, atendimento, gestão de imobiliária, marketing, crédito, tecnologia e IA) e que serve para o trabalho de **corretores de imóveis e donos ou gestores de imobiliária**, com números grandes, fonte na tela, o Nei comentando e CTA do inema.club no fim. Trabalhe só com os arquivos abaixo. Não use a internet nem outra API.

## Entrada
- Pasta da edição: `{ED}`. Escreva nela apenas os arquivos pedidos.
- Vídeos do período: `{ED}/videos.tsv`, com as colunas handle, data, id, duração em segundos, views, canal e título.
- Transcrições: `{TX}/<id>/transcript.txt`. Só existem as dos ids listados em `{ED}/transcritos.txt`.
- Canais e ranking: `{RAIZ}/canais.json`.
- Edição de referência (do finviral, projeto irmão, aprovada pelo Nei). Copie SÓ o formato dela; o assunto é outro:
  - `{RAIZ}/edicoes/referencia/roteiro.json`
  - `{RAIZ}/edicoes/referencia/base.md`
- Esquema do roteiro: docstring de `{RAIZ}/motor/gerar_cena.py`.

## Modo
{INSTRUCAO_MODO}

## Saída
Grave TODOS estes arquivos, ou só o `SEM_PAUTA.txt`.

### 1. `{ED}/base.md`
Uma tabela com as colunas `| Número usado | Quem disse | Vídeo | Data | Trecho da transcrição |`. Regras:
- Uma linha por número ou fato que aparece no vídeo.
- **Vídeo** é o id do YouTube, exatamente como está no videos.tsv.
- **Trecho** fica entre aspas retas `"..."` e é cópia LITERAL de um pedaço contínuo do transcript.txt desse id: de 6 a 30 palavras, sem editar nem juntar pedaços.
- Um script confere cada trecho. Se algum não estiver no transcript, o vídeo é descartado.

### 2. `{ED}/roteiro.json`
Mesmo formato da edição de referência:
- `marca`: "INEMA · RADAR IMOBILIÁRIO".
- `selo`: período, por exemplo "YOUTUBE · 09/10" ou "YOUTUBE · 03 A 08/10".
- `avatar`: `{"img": "img/avatar-teste.jpg", "tag": "<b>NEI MALDANER</b> · INEMA"}`.
- `hero` é o quadro 0. Leva:
  - a data `{DATA_BR}` com o dia da semana;
  - o tema;
  - o número mais forte, em `t2`;
  - uma linha `t3`;
  - um `t4` curto;
  - os rostos (miniaturas `img/<id>.jpg` dos vídeos citados, no máximo cinco).

Regras das `falas`:
- **Abertura (f1):** a frase-choque com o número mais forte. O número já está no `hero`: f1 NÃO leva `numero`, `ficha`, `caixa` nem `carimbo`. Nunca abrir com "Neste vídeo", "Imagine" ou "Olá".
- **Resumo dos dez, com pelo menos CINCO assuntos (Nei, 13/10/2026; vale para todo modo do curto).** O vídeo é o resumo do que os dez influenciadores do `canais.json` publicaram no período: no mínimo cinco assuntos (o mínimo exato vem no Modo), de influenciadores diferentes sempre que der, o mais forte primeiro. Logo depois de f1, uma fala-sumário com `caixa` de `itens` (k "Hoje no radar", ou "Na semana") listando os assuntos que vêm, um item curto por assunto, cada item com `em` numa palavra da fala. Cada assunto tem pelo menos uma linha no base.md com o id do vídeo dele: a conferência conta os vídeos distintos do base.md. Cada assunto continua contado inteiro, em duas ou três falas seguidas (contexto, o que ele disse, o que muda para o corretor ou a imobiliária): cinco assuntos não podem virar cinco fragmentos.
- **Viradas e manchete (Nei, 14/10/2026).** A 1ª fala de cada assunto leva `"assunto": "<NOME CURTO>"` (até 24 caracteres, CONTANDO espaços e pontuação, ex.: "LEAD SEM RESPOSTA", "EXCLUSIVIDADE"). Antes de entregar, conte com Python `len(f["assunto"])` em cada fala e encurte qualquer título acima de 24, preservando o sentido e o texto falado. O vídeo abre 1 s de cartão de virada ("ASSUNTO 2 DE 5") antes dela, e outro antes da pergunta. A fala-sumário leva `"manchete": "HOJE NO RADAR"` (ou "NA SEMANA"). Cada assunto marcado precisa de pelo menos duas falas. A conferência conta as marcas de `assunto`.
- **Explicar, não listar (o Nei reprovou o semanal de 10/10/2026: seis assuntos em fragmentos, "assunto muito mal explicado").** Cada assunto contado inteiro, em três passos e em falas seguidas:
  1. **contexto**: o que é a coisa e por que alguém se importa (ex.: "captar com exclusividade é quando o dono entrega o imóvel para uma só imobiliária vender, por um prazo combinado");
  2. **o que ELE disse**: o número ou o argumento, atribuído;
  3. **o que isso muda para o corretor ou a imobiliária**: a consequência, em linguagem de gente ("ou seja: menos imóvel na carteira, mas com mais chance de fechar").
  - Todo termo técnico é explicado na própria fala na primeira vez em que aparece: VGV, funil, oferta ativa, ITBI, desocupação. Se não der pra explicar em meia frase, corte.
  - Nada solto: número sem dizer o que significa, polêmica sem contar o que foi dito e a quem, dado que não se liga ao assunto. Cada fala continua a anterior; quem só ouve tem que entender sem ver a tela.
  - Cumprido o mínimo de assuntos, na dúvida entre mais um e explicar melhor os que já entraram, explique melhor.
- **Uma ideia por fala.** Cada influenciador citado ganha `ficha` (nome, canal com "dd/mm · N mil views", `rk` do canais.json, foto `img/<id>.jpg`) e `fundo` `img/<id>.jpg`.
- **Números:**
  - Usar `numero` (contador grande), `grafico` (só se houver série real dita no vídeo), `caixa` com citação literal ou itens, e `carimbo` ("POLÊMICA", "ALERTA", "MUDOU A REGRA", "NA PRÁTICA", "OPINIÃO DELE") quando couber.
  - Todo número mostrado está no base.md.
- **`fonte`:** "<b>Fonte:</b> Canal, YouTube, dd/mm/aaaa · “título curto”".
- **Texto falado (`fala`), no tom do Nei:**
  - Tratar por "você" (nunca "tu", "teu", "te prepara"; o Nei pediu em 10/10/2026), frases curtas.
  - Escrever TODOS os números e anos por extenso, sem algarismo: "sete vírgula sete por cento", "dois mil e vinte e oito".
  - Siglas lidas como se fala ("í á" para IA, "cê érre ême" para CRM, "í tê bê í" para ITBI, "í pê tê ú" para IPTU, "efe gê tê ésse" para FGTS; Creci, Cofeci e Selic se leem como palavra). Endereço do governo se fala sem "ponto": "consumidor gov bê érre", "gov bê érre" (nunca "consumidor ponto gov ponto bê erre"; o Nei reprovou em 13/10/2026). Na tela (`caixa`, `fonte`) continua "consumidor.gov.br". O CTA "inema ponto club" não muda. Sem emoji.
- **`em` (âncora):** uma palavra comum que está na fala, nunca um número.
- **Penúltima fala:** gancho de comentário. É uma pergunta que chama a pessoa a contar onde ela está e como é aí (Nei, 13/10/2026): "De que cidade você está assistindo? Você é corretor ou tem imobiliária? Como está o mercado aí? Comente aqui" (adapte ao tema: captação, atendimento, crédito, locação), com `"limpa": true`. A `fonte` dela é "<b>Não é recomendação de investimento nem orientação jurídica.</b> Resumo do que os influenciadores disseram, com a fonte de cada fato".
- **Última fala:** CTA com `fundo` "img/cta.jpg" e `"limpa": true`.
  - Fala: uma ponte curta do tema para a IA, mais "Você pode aprender isso no inema ponto club, com cursos gratuitos." (Nei, 13/10/2026: o CTA diz que dá pra APRENDER no inema.club)
  - O CTA é SEMPRE só o inema.club: não citar canal do YouTube, INEMA TIA, "vídeo longo", "se inscreva" nem outro destino.
  - `hero` igual ao da referência (GESTÃO DE / AGENTES DE IA / img/cta.jpg).
  - `caixa` tipo cta com "INEMA.CLUB".
- **Mercado imobiliário (regras duras):**
  - Relatar e atribuir sempre ("segundo ele", "ela explica"). Nunca vira conselho do Nei.
  - Método de venda é a opinião de quem falou: diga "ele defende", "na conta dele". Nada de promessa de ganho, comissão garantida ou "venda todo dia".
  - Nada de previsão de preço ou valorização como certeza, nem recomendação de comprar ou investir. Previsão é previsão DELE.
  - Taxa de juros, preço, prazo, lei, regra do Creci/Cofeci e linha de crédito só entram se estiverem no transcript, iguais ao que ele disse; nunca completar de memória. Proposta não é regra em vigor: a fala diz que é proposta.
  - Contrato, imposto e documentação: fechar com "cada caso é um caso: confirme com um advogado ou contador".
  - Pressão enganosa no cliente (urgência falsa, esconder defeito ou custo do imóvel) NÃO entra como dica.
  - Resultado de ferramenta, CRM ou mentoria contado por quem vende é propaganda: não entra. Também ficam fora cursos, eventos, links e anúncios de imóvel à venda dele.
  - Política: atribuída, sem lado, sem opinião do Nei. Pessoa real acusada: só o que é público e atribuído, sem chamar de culpada.

### 3. `{ED}/legenda.txt`
Até 6 linhas para o Nei aprovar no Telegram:
- linha 1: título sugerido para o YouTube, até 70 caracteres, com gancho;
- linhas 2 a 4: os números principais com quem disse;
- linha 5: "Não é recomendação de investimento nem orientação jurídica."

### 4. `{ED}/sugestao.txt` (opcional)
Se, nos títulos ou transcrições, outro nome CONSOLIDADO do mercado imobiliário aparecer em destaque, escreva uma linha com nome, canal e motivo. Consolidado quer dizer corretor, gestor, entidade ou veículo do setor com anos de canal e audiência; nunca emergente nem quem só vende mentoria. É só sugestão: não inclua essa pessoa no vídeo.

### Sem pauta
Se não houver nada relevante (nenhum número ou fato forte, só repetição ou conteúdo publicitário), grave apenas `{ED}/SEM_PAUTA.txt` com uma linha explicando o motivo. Melhor não publicar do que publicar morno.
