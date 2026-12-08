# Mr. Control

Controle de consumo de suplemento a pasto. Endereço: **https://mr-control-app.github.io**

```
Planilhas "Folha Suplementação" ──► App (lê no navegador) ──► Banco (Supabase) ──► todos os usuários da fazenda
```

O app lê as planilhas no próprio aparelho e grava no banco só o conteúdo delas (retiro, mês, pastos, cabeças, sacos por data).
Quem tem acesso à fazenda vê tudo salvo, em qualquer aparelho. O Mr. Control é **independente do Mr. Report**:
outro endereço, outro banco e outro cadastro de pessoas.

| Pasta / arquivo | O que tem |
|---|---|
| `index.html` | o app |
| `config.js` | endereço e chave **pública** do banco |
| `sw.js` | funcionamento sem internet (só arquivos do app) |
| `supabase/01_mr_control.sql` | tabelas, login, permissões e funções do banco |
| `.github/workflows/manter-ativo.yml` | evita que o Supabase gratuito pause o banco |

Nenhum dado de fazenda e nenhuma senha ficam neste repositório.

---

## Quem vê o quê (igual ao Mr. Report)

| Papel | Como entra | Pode |
|---|---|---|
| **Administrador** | usuário (nome.sobrenome) + senha | todas as fazendas; cadastra fazendas e pessoas; apaga planilhas; edita e restaura ajustes |
| **Técnico** | usuário + senha | só as fazendas ligadas a ele; envia e apaga planilhas e lançamentos; edita ajustes, fórmulas e retiros; **cadastra fazendas** (ficam ligadas a ele) e edita as dele, sem desativar; **cadastra capatazes** das fazendas dele e libera os retiros |
| **Capataz** | usuário + senha própria (6+ caracteres) | vê todos os resultados das fazendas marcadas; **lança só nos retiros liberados** pelo administrador; não envia planilhas nem altera ajustes |
| **Observador** | só a senha da fazenda | vê tudo da própria fazenda; não lança, não envia planilhas, não altera nada |

O banco confere cada permissão (não só a tela): capataz lançando fora dos retiros liberados é recusado.
**Lembrar de mim** (tela de entrada, vem marcado): fica conectado no aparelho por até 6 meses e o usuário já vem
preenchido. Desmarcado: a sessão dura 12 horas e acaba ao fechar o navegador (bom para aparelho compartilhado).
Liberar capataz: aba **Pessoas** → papel Capataz → marque a fazenda → aparecem os retiros dela → marque os liberados.
A lista de Pessoas fica agrupada por fazenda.

Segurança: senhas guardadas com criptografia; 10 senhas erradas em 15 minutos bloqueiam o endereço por 15 minutos;
sessão vale 180 dias no aparelho; trocar a senha de uma fazenda ou desativar uma pessoa desconecta na hora.
Cada envio, substituição e exclusão de planilha fica registrado com nome e horário (aba **Planilhas**).

---

## Instalação (uma vez)

### 1. Banco de dados (Supabase): projeto próprio do Mr. Control
1. Em **supabase.com**, crie um projeto novo chamado `mr-control`, na região *South America (São Paulo)*.
   **Não use o projeto do Mr. Report.** O plano gratuito permite 2 projetos ativos.
2. Abra **SQL Editor → New query**, cole todo o conteúdo de `supabase/01_mr_control.sql` e clique em **Run**.
3. Abra outra query, troque nome, usuário e senha pelos seus e rode:
   ```sql
   select public.definir_primeiro_adm('Seu Nome Completo', 'nome.sobrenome', 'uma-senha-forte');
   ```
   A senha precisa ter pelo menos 8 caracteres. As próximas pessoas são cadastradas pelo app.
4. Anote:
   - **URL do projeto**: Project Settings → Data API (formato `https://xxxx.supabase.co`);
   - **Chave pública**: Project Settings → API Keys, a *publishable* (`sb_publishable_...`) ou *anon*.
     **Nunca** use a chave *secret* / *service_role*.

### 2. Ligar o app ao banco
5. No GitHub, abra `config.js` → ícone de lápis → preencha `url` e `chave` → **Commit changes**.
   Essas duas informações podem ficar visíveis: o banco só aceita as funções com login.
6. Em 1 a 2 minutos, abra **https://mr-control-app.github.io**. Deve aparecer a tela de login.

### 3. Primeiro uso
7. Entre com o seu usuário. Na aba **Fazendas**, cadastre cada fazenda: código (ex.: `mafra`), nome e **senha da equipe**.
8. Na aba **Pessoas**, cadastre os técnicos e marque as fazendas de cada um.
9. Escolha a fazenda, abra a aba **Planilhas** e clique em **Lançar planilhas**. Pode selecionar várias de uma vez.
   Reenviar o mesmo retiro e mês **substitui** a versão anterior (para correções).
10. No celular: abra o endereço e use "Adicionar à tela inicial".

### Atualizações do banco (rodar de novo sempre que o arquivo SQL mudar)
Supabase → **SQL Editor → New query** → cole o arquivo `supabase/01_mr_control.sql` inteiro → **Run**.
Pode rodar quantas vezes quiser: ele cria o que falta e atualiza as funções, **sem apagar dados**.
Se aparecer o aviso "destructive operation", é só a troca de funções antigas por novas: confirme.
Última mudança: técnicos cadastram fazendas e capatazes.

### 4. Manter ativo
O Supabase gratuito pausa o projeto depois de 7 dias sem uso. O robô `Manter ativo` (aba **Actions**) chama o banco
a cada 3 dias sozinho. Para testar: **Actions → Manter ativo → Run workflow** (deve terminar com ✅).

---

## Visão geral
- Indicadores (4 quadros do mesmo tamanho): consumo real, variação contra a meta, **pastos dentro da meta** (% em
  destaque e, numa linha, quantos pastos estão dentro / acima / abaixo) e **animais do mapa de gado** (com a lotação).
- **Animais (mapa de gado)** = o número de animais do **cabeçalho da planilha** (linha 5: total e por suplemento,
  colunas F a L). Por retiro, vale o último mês do período; com um produto filtrado, a coluna desse suplemento nesse
  mês (retiro que trocou de suplemento conta 0 no antigo). Esse número será base de várias análises futuras.
- Dois gráficos lado a lado: **consumo por retiro** e **consumo por suplemento** (consumo × meta × faixa de tolerância),
  para consulta rápida mesmo com filtros aplicados.
- **Cabeças por retiro (mapa de gado)**: número de animais de cada retiro no último mês do mapa, com a % do total.
  Com filtro de produto, conta só os animais daquele suplemento.
- Cada suplemento tem uma cor fixa (a posição dele em Ajustes), igual em todos os gráficos.
- A tabela Resumo por retiro fica na aba **Relatório**.
- No Relatório, **Proporção de animais por suplemento** (barra 100% e tabela, pelo mapa de gado) e **Animais por retiro**: barra = mapa de gado dividido por suplemento; traço preto = animais
  suplementados (média de cabeças nos tratos do período). Traço depois da barra = mais animais nos tratos que no mapa.

## Histórico
- O gráfico principal é interativo:
  - **Indicador:** consumo, % da meta, sacos ou animais.
  - **Período:** 6 meses, 12 meses ou tudo (vale também para os gráficos de animais e lotação).
  - **Comparar:** geral, por retiro ou por suplemento. Até 4 linhas de cada vez; por padrão, os 4 de maior volume.
    Cada um mantém a sua cor enquanto estiver marcado.
  - **Passar o dedo ou o mouse** num mês mostra um balão com consumo, meta, % da meta, animais, lotação e sacos
    (ou o valor de cada linha comparada). No teclado: setas e Enter.
  - **Tocar num mês** (no gráfico ou nas barras de animais e lotação) abre o detalhe daquele mês: números do mês e
    consumo por retiro e por suplemento. O botão "Ver este mês na Visão geral" aplica o filtro do mês.

## Aba Capatazes (resultado do mês)
- Um quadro por retiro, para enviar ao capataz: pastos na meta (placar), mensagem do mês, cabeças do retiro (mapa de
  gado), consumo, meta e atingimento; e a tabela por pasto: **cabeças** (último trato do mês), suplemento, **meta**,
  **consumo**, **atingimento** (consumo ÷ meta, com barra e faixa de tolerância) e situação.
- Cores: **na meta = verde forte** (etiqueta cheia com ✓, a que se quer alcançar); **acima da meta = verde claro**;
  **abaixo da meta = vermelho**.
- Mês: o filtrado ou, sem filtro, o último mês com consumo calculado. Escolha um retiro (o capataz já abre no dele).
- **Imprimir / PDF** (um retiro por página) e **Enviar (WhatsApp)**: texto pronto com ✅ 🟢 🔴 por pasto (compartilha
  no celular; no computador, copia para colar na conversa).

## Navegação
As abas ficam em 4 grupos (linha de cima); embaixo aparecem só as abas do grupo escolhido. Ao voltar a um grupo,
abre a última aba usada nele. Os endereços das abas (#pastos, #fabrica…) continuam os mesmos.

| Grupo | Abas |
|---|---|
| **Análises** | Visão geral, Relatório, Pastos, Capatazes, Histórico, Auditoria |
| **Campo** | Lançamentos |
| **Fábrica** | Fórmulas e batidas, Fábrica, Logística |
| **Cadastros** | Retiros, Planilhas, Ajustes, Fazendas e Pessoas (técnico e administrador) |

## Aba Lançamentos
Tela centralizada, pensada para a equipe de campo no celular. As planilhas são enviadas na aba **Planilhas**.
1. **Retiro**: toque no botão do retiro (ou "+ Outro").
2. **Número do pasto**: toque no pasto (os pastos do retiro aparecem como botões; digitar filtra).
   Animais, tipo de sal, peso e categoria vêm do último trato daquele pasto.
3. **Número de animais** e 5. **Sacos**: número grande com botões − e +.
4. **Tipo de sal**: toque no produto (ou "+ Outro").
6. **Data**: Hoje, Ontem, Anteontem ou "Outra data" (só datas passadas; o banco também recusa data futura).

Cada etapa fica verde quando preenchida; antes de lançar aparece um resumo e, depois, o consumo do trato anterior.
- **Quem lança**: administrador e técnico (qualquer retiro) e capataz (só os retiros liberados para ele).
  **Quem apaga**: administrador e técnico (fica no registro). O login com a senha da fazenda só consulta.
- **Mesmo pasto e dia** lançado de novo **corrige** o anterior (não duplica).
- **Planilha x app**: se a planilha do mês trouxer o mesmo retiro, pasto e dia, vale a planilha ("Já está na planilha").
- **Sem internet**: fica guardado no aparelho, já entra nas contas e é enviado sozinho quando a conexão volta.

## Gráficos das abas de análise
Relatório, Pastos, Histórico, Logística e Auditoria abrem com gráficos-resumo; as tabelas completas ficam no fim,
em **Detalhamento**. Passe o mouse (ou toque) nas barras e pontos para ver os valores. Nos gráficos de pastos,
tocar abre os tratos do pasto; em Auditoria, tocar num tipo de alerta filtra a tabela.

## Aba Fórmulas e batidas
- **Insumos e preços**: nome e **preço por kg (R$/kg)**; o app guarda a data do preço.
- **Fórmulas**: a **% de inclusão** de cada insumo (a soma precisa dar 100%; o app não salva se não der). Mostra o
  quanto cada insumo pesa no custo, o **custo por kg** (Σ % × R$/kg) e o custo do saco. Ligue a fórmula a um produto
  (tipo de sal) dos Ajustes: o custo dela passa a ser o preço desse produto (travado em Ajustes) e entra na Logística.
- As fórmulas aparecem **fechadas**, uma linha cada (nome, produto ligado, ativa/inativa, soma das inclusões e
  custo por kg). Toque para abrir; só uma fica aberta por vez.
- **Dieta ativa/inativa**: a inativa continua guardada, mas vai para o fim da lista e **não entra** na calculadora da
  Fábrica, no planejamento de batidas, na compra de insumos nem no custo do produto (Logística/Ajustes).
- Os **kg de cada insumo** saem na aba **Fábrica**: % de inclusão × tamanho do misturador.
- **Planejamento de batidas**: a previsão do próximo mês em kg a produzir (e nº de batidas no último misturador
  usado na Fábrica) e a lista de **compra de insumos** (kg × % de inclusão, com custo estimado).
- Cadastros antigos são convertidos ao abrir: preço da embalagem ÷ kg da embalagem = R$/kg; kg de cada insumo na
  batida ÷ total = % de inclusão.
- Técnico e administrador editam e clicam em **Salvar fórmulas e preços**; os demais só consultam.

## Aba Fábrica
- **Calculadora da batida** (todos usam): toque na fórmula (da aba Fórmulas e batidas), digite o tamanho do
  misturador (os últimos usados viram atalhos) e o nº de batidas: aparecem os kg de cada insumo (proporcional à
  fórmula), quantos sacos rende e o custo. **Imprimir** gera uma ficha com coluna "Conferido".
- **Registrar produção**: anota as batidas feitas (fórmula, misturador, nº de batidas e kg de cada insumo usado);
  a aba mostra os **insumos usados no mês**.
- **Registrar saída**: uma carga para um retiro, com um ou mais produtos (tipo de suplemento + quantidade em sacos
  ou kg; o app converte pelo peso do saco). Dá para corrigir e apagar.
- **Quem registra**: técnico e administrador. Capataz e observador veem a calculadora e os registros.
- **Logística**: quando há saída registrada no app para o retiro e mês, ela **vale mais** que a do cabeçalho da
  planilha (marcada "app" na conciliação e no estoque teórico).

## Aba Retiros
- Lista os retiros que aparecem nas planilhas e lançamentos. No primeiro acesso, a **área útil** vem do cabeçalho da
  planilha mais recente: confira e clique em **Salvar retiros**.
- **Área dos pastos** (opcional): os pastos vêm dos lançamentos (nome fixo, só informativo); preencha a área de cada.
  Com todos preenchidos, a área do retiro passa a ser a soma.
- Mostra lotação (UA/ha) com a área cadastrada, pastos com trato no último mês, ocupação e capatazes liberados.
- O cadastro **não muda** os pastos dos lançamentos. Fica salvo com os Ajustes da fazenda.

## Sem banco configurado
Com `config.js` vazio, o app funciona em **modo local**: as planilhas inseridas ficam salvas só naquele aparelho.

## Regras de cálculo (iguais ao BI Consumo v2)
- Consumo do trato = kg ÷ cabeças-dia até o próximo trato do mesmo Retiro + Pasto, mesmo que esteja na planilha
  do mês ou ano seguinte. Na virada do mês, os dias de cada mês usam as cabeças daquele mês.
- Consumo de um grupo = soma dos kg ÷ soma das cabeças-dia.
- **Saída presumida do lote** (a fazenda não tem lotes fixos por pasto): se o pasto fica mais dias sem fornecimento
  do que o limite do suplemento, entende-se que o lote saiu depois do último trato, e esse trato é calculado com o
  **intervalo médio de fornecimento** daquele suplemento, em vez dos dias até o próximo trato.
  - Limite: "Máx. sem fornecimento (dias)" do produto em **Ajustes**; em branco = média do intervalo + 50%,
    nunca menos que 7 dias.
  - Média: do retiro no mês (5+ intervalos); senão da fazenda no mês; senão da fazenda nos 3 meses anteriores.
    Intervalos acima de 30 dias nunca entram na média.
  - Pastos escritos de jeitos diferentes são o mesmo (espaços e zeros à esquerda não contam: 07 = 7, PQ 01 = PQ1).
  - Se o trato seguinte tem **exatamente o mesmo nº de cabeças**, é o mesmo lote atrasado: vale o intervalo real
    (até 15 dias; MUB até 30).
  - O último trato de cada pasto também vira saída presumida se a data mais recente do retiro já passou do limite.
- Meta = peso estimado × % do produto; faixa = meta ± tolerância (25%). Produtos, metas, preços e regras ficam na aba
  **Ajustes**, por fazenda.
- O ano vem da data do trato; o mês aparece como "Setembro/2026".

## Formato esperado da planilha
Uma aba por retiro. B3 = retiro; B4 = mês; linha 5 = saída de fábrica (B) e animais por produto
(F MUB, G Adensado, H a L = 0.1 a 0.5); linha 7 = cabeçalho (Pasto, Quant. Animais, Peso Estimado, Categoria,
Tipo de sal, Área Retiro e uma coluna por data); a partir da linha 8, sacos fornecidos em cada data.
