# Demandas futuras — Banca Lab

Atualizada em 19/12/2026. Só o rascunho do item 2 foi feito. Os itens 19 e 21 foram decididos (ver "Decisões").

## Antes de vender (direitos e exposição)

1. **Reescrever o conteúdo baseado no Decorebas**, com cuidado. Sugestão: escrever a partir de diretrizes e fontes primárias, e não só trocar as palavras.
2. **Criar uma classificação própria** (Área → Especialidade → Tema), sem os códigos e agrupamentos do cursinho, partindo das tags da USCS. *Rascunho v1 feito (CLASSIFICACAO_rascunho_v1.md); falta revisar e comparar com uma fonte pública.*
3. **Retirar os códigos antigos** da ficha, das sessões e dos arquivos de estudo.
4. **Restringir as 20 sessões públicas** da USCS (menu Compartilhar).
5. **Consultar um advogado** de propriedade intelectual: provas das bancas, Decorebas e grade.

## Estrutura do produto

6. **Repositório com um registro por questão.**
7. **Taxonomia única** para todas as bancas. Temas que aparecem em duas áreas (asma, meningite, doença celíaca...) trazem as questões de adulto e de criança juntas, com filtro por área.
8. **Sessão por banca ou por assunto** (misturando bancas).
9. **Motor único** com as ferramentas, separado do conteúdo.
10. **Preencher em todas as questões** competência, formato, armadilha e dificuldade, se forem virar filtro.
11. **Converter a USCS** para o novo formato.

## Plataforma e venda

12. Login e progresso do aluno.
13. Chats Aprofundar e Contestar por API, com limite de uso e custo no preço.
14. Hospedagem própria. Banco de dados: **Supabase** (projeto novo já criado). Hospedagem das telas: a definir.
15. Integração com a Hotmart (conferir as regras deles, inclusive para conteúdo médico).
16. Testar com poucos alunos antes de abrir.

## Custo do chat

- **Testar o custo real por aluno** com mensagens reais, comparando modelos pela qualidade em questões médicas. Estimativa inicial: cerca de US$ 1 a US$ 15 por aluno por mês, com 300 mensagens.
- **Definir o limite de mensagens por aluno** e quando o chat usa busca na web.

## Posicionamento

17. Diferencial principal: **aprendizagem ativa** ("aprenda respondendo, não assistindo aula").
18. Comparar os diferenciais com as plataformas que já existem.

## Em aberto

20. Vender por banca ou por assinatura. O sistema deve aceitar as duas formas de liberação.
22. Quais bancas entram no lançamento, além da USCS.

## Sistema (chat Banca Lab)

23. Liberar o acesso desta sessão à pasta do Google Drive com os arquivos.
24. Avaliar se o repositório `bancalab` no GitHub deve ficar privado (hoje está público).
25. Conectar esta sessão ao projeto do Supabase com uma chave guardada fora do código.
26. Cópias de segurança automáticas do banco desde o início.

## Decisões

- **19. Lançamento:** com várias bancas (decidido em 19/12/2026).
- **21. Público:** alunos e também cursinhos e mentorias (decidido em 19/12/2026).
- **Banco de dados:** Supabase (decidido em 19/12/2026).
- **Ambientes:** dois projetos Supabase em São Paulo, `bancalab-teste` e `bancalab-producao`. O projeto vazio de Ohio foi pausado (decidido em 19/12/2026).

## No lançamento

27. Passar `bancalab-producao` para o plano Pro e mover `bancalab-teste` para uma organização gratuita separada.
