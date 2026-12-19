# Estrutura do banco de dados — proposta v1

19/12/2026. **Proposta para aprovação.** Nada foi criado no Supabase.

Base: arquivos reais da USCS no Drive.

- `sessoes/kit_v11_3/exemplo_generico/` (formato do conteúdo por questão)
- `sessoes/cir_2026/deck/` (cartões e seus ângulos)
- `dna/dados/*.psv` (DNA por questão)
- `gabaritos/gabaritos_USCS_2022-2026.csv`
- `TAXONOMIA_USCS_v1_2026-12-16.md`

---

## 1. Visão geral

O banco tem quatro blocos. Cada bloco tem regras de acesso próprias.

| Bloco | O que guarda | Quem lê | Quem altera |
|---|---|---|---|
| **A. Conteúdo** | Bancas, provas, questões, comentários, cartões, classificação, DNA | Aluno com acesso comprado (só conteúdo publicado) | Editor e administrador |
| **B. Venda e acesso** | Produtos, acessos, instituições, avisos da Hotmart | O próprio aluno (só os seus acessos) e o gestor da instituição | Sistema (Hotmart) e administrador |
| **C. Estudo do aluno** | Respostas, marcações, sessões, cartões revisados, chats | Só o próprio aluno. O gestor B2B vê apenas resumos | O próprio aluno |
| **D. Administração** | Registro de alterações, sinalizações | Administrador | Sistema |

---

## 2. Bloco A: conteúdo

### 2.1 Classificação

| Tabela | Campos principais | Observação |
|---|---|---|
| `areas` | nome | Clínica Médica, Cirurgia, Pediatria, Ginecologia e Obstetrícia, Medicina Preventiva |
| `especialidades` | área, nome | Ex.: Clínica Médica → Hepatologia |
| `temas` | especialidade, nome | Ex.: Encefalopatia hepática |
| `tema_equivalente` | tema, tema | Liga temas iguais em áreas diferentes (asma no adulto e na criança). Quem estuda "asma" recebe os dois, com filtro por área |

**Códigos do DNA** (tabelas fixas, a partir da taxonomia USCS):

| Tabela | Códigos |
|---|---|
| `competencias` | DX, DDX, COND, TTO, EXAME, IMG, MBE, PREV, GESTAO, ETICA, MEM |
| `formatos` | F-CASO, F-TEORICA, F-ITENS, F-COLUNAS, F-IMG, F-NEG, F-SERIE |
| `armadilhas` | AR-DOSE, AR-INVERSAO, AR-QUASE_CERTA e outros 7 |
| `dificuldades` | D1, D2, D3 |

Esses quatro campos **já existem por questão** nos arquivos de DNA (`dna/dados/*.psv`), e por isso podem virar filtro desde o início.

> **Fica de fora:** o código de módulo do cursinho (campo `mod` nos arquivos atuais, como "CM2-DM" ou "CM4-INS") **não entra no banco**, conforme a decisão sobre direitos autorais.

### 2.2 Bancas e provas

| Tabela | Campos principais |
|---|---|
| `bancas` | sigla (USCS), nome, estado |
| `provas` | banca, ano, número de alternativas (4 ou 5), observações |

### 2.3 Questões

| Tabela | Campos principais |
|---|---|
| `questoes` | código (`USCS-2026-Q01`), prova, número, área, tema, competência, formato, armadilha, dificuldade, enunciado, alternativas, **gabarito oficial**, fonte do gabarito, situação (rascunho, revisada, publicada, anulada), data da revisão |
| `questao_imagens` | questão, arquivo (no armazenamento do Supabase), legenda |

**Regra:** o gabarito oficial nunca é alterado pelo sistema. Divergências vão para o campo `aviso` do comentário.

### 2.4 Comentário da questão (aparece depois da resposta)

Uma linha por questão. Os campos seguem o formato atual do kit:

| Campo no banco | Campo atual | O que é |
|---|---|---|
| `regra_de_ouro` | `regra_ouro` | Frase-resumo |
| `por_que` | `porque` | Por que a certa é certa |
| `erradas` | `alts_erradas` | Por que cada errada está errada |
| `revisao_flash` | `flash` | Lista curta de pontos |
| `revisao` | `revisao` | Blocos com título e texto |
| `macete` | `macete_txt` | Macete |
| `mini_aula` | `mini` | Blocos da mini-aula |
| `aviso` | `aviso` | Gabarito oficial diverge do tecnicamente correto |
| `norma_atual` | `atualizacao` | O que mudou na norma desde a prova |
| `fontes` | `fonte_ref` | Fontes citadas |

### 2.5 Os dois tipos de "ângulo"

Hoje há **dois conteúdos diferentes** com o nome "ângulo". O banco os separa:

| | **Ângulo da questão** (tipo C) | **Ângulo do cartão** |
|---|---|---|
| Onde está hoje | `conteudo_*.json` → `angulos` | `deck/angulos_*.json` |
| Formato | Nova **questão de múltipla escolha**: enunciado, alternativas, gabarito, por quê | **Pergunta e resposta curtas**, sem alternativas |
| Ligado a | Uma questão | Um cartão |
| Tipos | (sem tipo) | E se mudar, Diferencial, Número ou corte, Conduta, Contraindicação, Norma atual |
| Tabela proposta | `questao_variacoes` | `cartao_angulos` |

### 2.6 Cartões (flashcards)

| Tabela | Campos principais |
|---|---|
| `cartoes` | questão de origem (ou nenhuma, se for cartão da banca), banca, tema, pergunta, resposta, por quê (lista), "não confundir", aviso, norma atual, fonte |
| `cartao_angulos` | cartão, tipo, pergunta, resposta |

### 2.7 Dados da banca

| Tabela | Campos principais |
|---|---|
| `incidencia` | banca, tema, número de questões, faixa (A/B/C), posição na fila de prioridade |
| `siglas` | sigla, significado (glossário usado nas telas) |

---

## 3. Bloco B: venda e acesso

| Tabela | Campos principais | Observação |
|---|---|---|
| `perfis` | usuário, nome, papel (aluno, gestor, editor, administrador) | O login e a senha ficam no Supabase Auth, nunca nesta tabela |
| `produtos` | nome, tipo (banca ou assinatura), código do produto na Hotmart | Aceita as duas formas de venda, ainda a definir |
| `produto_bancas` | produto, banca | Quais bancas cada produto libera. Uma assinatura libera todas |
| `acessos` | usuário, produto, origem (Hotmart ou instituição), início, fim, situação | É o que o sistema consulta para liberar o conteúdo |
| `instituicoes` | nome, CNPJ, número de vagas | Para cursinhos e mentorias (B2B) |
| `instituicao_membros` | instituição, usuário, papel (gestor ou aluno) | |
| `hotmart_eventos` | identificador do evento, tipo, conteúdo recebido, data, resultado | O identificador é **único**: o mesmo aviso não é processado duas vezes |

---

## 4. Bloco C: estudo do aluno

| Tabela | Campos principais |
|---|---|
| `sessoes_estudo` | aluno, filtros escolhidos (banca/ano/área, tema ou "meus erros"), posição atual, pausada, iniciada em, terminada em |
| `respostas` | aluno, questão, sessão, alternativa marcada, acertou, marcou dúvida, tempo gasto, data |
| `marcacoes` | aluno, questão, estrela, trechos marcados (marca-texto) |
| `cartoes_revisados` | aluno, cartão, lembrou ou não, data |
| `chats` | aluno, questão, tipo (Aprofundar ou Contestar), data |
| `chat_mensagens` | chat, quem falou (aluno ou assistente), texto, tokens gastos, data |
| `uso_chat_mensal` | aluno, mês, mensagens, custo estimado. Serve para aplicar o limite de uso |

---

## 5. Bloco D: administração

| Tabela | Campos principais |
|---|---|
| `log_alteracoes` | quem, o quê (tabela e registro), antes, depois, quando. Preenchida automaticamente |
| `sinalizacoes` | questão, aluno, motivo (por exemplo, uma contestação que "não se sustenta"), situação. Fila para o editor revisar |

---

## 6. Regras de acesso (RLS)

As regras são ativas em **todas** as tabelas desde a criação.

| Quem | Pode |
|---|---|
| Visitante sem login | Nada, além da página de venda |
| Aluno | Ler questões, comentários e cartões **publicados** das bancas que comprou. Ler e gravar **só os próprios** dados de estudo |
| Gestor B2B | Ver o resumo de desempenho dos alunos **da sua instituição**. Não lê chats |
| Editor | Criar e alterar conteúdo. Não vê dados de alunos |
| Administrador | Tudo, sempre com registro em `log_alteracoes` |
| Sistema (Hotmart) | Gravar em `hotmart_eventos` e `acessos`, só pelo servidor |

---

## 7. Pontos para decisão

1. **Questões anuladas:** entram na plataforma com o aviso "anulada" ou ficam fora? A taxonomia USCS tem pelo menos uma.
2. **Status de estudo** (S-NOVO, S-FRAGIL, S-INSTAVEL, S-CONSOLIDADO, da taxonomia USCS): devem ser calculados por aluno a partir das respostas? Minha proposta é que sim.
3. **Conteúdo baseado no Decorebas:** o banco aceita esse conteúdo, mas ele só deve ser **publicado** para alunos depois da reescrita (demanda 1). Proposta: importar como "rascunho" até lá.
4. **Tempo de guarda dos chats:** necessário para a LGPD.

## 8. Como revisar esta proposta

Esta etapa é só um documento, sem nada aplicado no banco.

1. Leia as seções 1 e 6 (visão geral e quem pode o quê). São as que mais afetam o produto.
2. Confira na seção 2.5 se a separação entre os dois tipos de ângulo corresponde ao que você conhece das sessões.
3. Responda os 4 pontos da seção 7.
4. O Diego revisa os nomes das tabelas e os campos.

## 9. Próximos passos, depois da aprovação

1. Escrever as tabelas e as regras de acesso como arquivos de migração no GitHub.
2. Aplicar **só no `bancalab-teste`**.
3. Testar as regras com usuários fictícios (aluno com e sem acesso, gestor, editor). O roteiro de teste vem junto.
4. Importar uma prova da USCS no teste e conferir as contagens contra os arquivos originais.
5. Só então aplicar no `bancalab-producao`.
