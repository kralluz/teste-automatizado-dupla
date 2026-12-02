# Atividade 2: Teste Automatizado no Navegador

**Dupla:** Carlos Henrique Alves e Felipe Gomes Rosa
**Usuários do GitHub:** @kralluz e @zirilu
**Curso:** Bacharelado em Sistemas de Informação, 8º período
**Disciplina:** Teste de Software
**Ferramenta:** Gravador (Recorder) do Google Chrome, versão 157
**Sistema testado:** SauceDemo (https://www.saucedemo.com/)
**Data da execução:** 02/12/2026

## Classificação do teste
| Critério | Rótulo | Justificativa |
| --- | --- | --- |
| Nível | Sistema | Os testes usam a loja completa pelo navegador, do login ao fim da compra. |
| Objetivo | Funcional | Conferem se login, carrinho e compra fazem o que deveriam. |
| Visão do código | Caixa-preta | Só são usados os dados digitados e o que aparece na tela, sem ver o código. |
| Execução | Dinâmico | A loja funciona de verdade a cada reprodução. |
| Modo | Automatizado | O Gravador repete os passos e confere as verificações. |
| Motivo | Teste novo e regressão | Primeiro os testes foram criados; depois foram repetidos com o `problem_user`. |

## Testes automatizados
Cada verificação confere se o elemento existe e se o texto dele é exatamente o esperado.

| ID | O que o teste faz | Verificação (resultado esperado) | Arquivo |
| --- | --- | --- | --- |
| TA-01 | Entra com `standard_user` e `secret_sauce` | O título da página de produtos é "Products" | [gravacoes/ta-01.json](gravacoes/ta-01.json) |
| TA-02 | Tenta entrar com `standard_user` e `senha_errada` | Aparece a mensagem "Epic sadface: Username and password do not match any user in this service" | [gravacoes/ta-02.json](gravacoes/ta-02.json) |
| TA-03 | Entra e adiciona a Sauce Labs Backpack ao carrinho | O ícone do carrinho mostra "1" | [gravacoes/ta-03.json](gravacoes/ta-03.json) |
| TA-04 | Entra, adiciona a mochila e conclui a compra | Aparece a mensagem "Thank you for your order!" | [gravacoes/ta-04.json](gravacoes/ta-04.json) |

## Resultados
| Teste | standard_user | problem_user | Observação |
| --- | --- | --- | --- |
| TA-01 | Passou | Passou | Com `problem_user`, o login funciona, mas todos os produtos mostram a mesma foto de cachorro. A verificação não percebe isso. |
| TA-02 | Passou | Não se aplica | O teste já usa uma senha errada de propósito. |
| TA-03 | Passou | Passou | A mochila entra no carrinho, mesmo com a foto errada. |
| TA-04 | Passou | Falhou | Parou no passo 18 de 19 (Click em Finish). Na tela: "Error: Last Name is required". |

## Evidências
Nas três capturas com `problem_user`, um botão da barra do Windows foi coberto por mostrar um telefone pessoal.

![TA-01](evidencias/ta-01-passou.png)
![TA-02](evidencias/ta-02-passou.png)
![TA-03](evidencias/ta-03-passou.png)
![TA-04](evidencias/ta-04-passou.png)
![TA-01 problem_user](evidencias/ta-01-problem-user.png)
![TA-03 problem_user](evidencias/ta-03-problem-user.png)
![TA-04 problem_user](evidencias/ta-04-problem-user.png)

Vídeo da reprodução: [evidencias/reproducao-standard-user.mp4](evidencias/reproducao-standard-user.mp4)

## Defeito encontrado
https://github.com/kralluz/teste-automatizado-dupla/issues/1

## Como reproduzir estes testes
1. Abra o Google Chrome em https://www.saucedemo.com/
2. Abra as Ferramentas do desenvolvedor e o painel Recorder
3. Clique em Import e escolha um arquivo da pasta gravacoes
4. Clique em Replay

## Respostas às perguntas para refletir
1. Mudou o modo: antes era manual e agora é automatizado. O motivo também ganhou a regressão, porque os testes foram repetidos com outro usuário. O resto continuou igual: sistema, funcional, caixa-preta e dinâmico.
2. Porque a verificação é o resultado esperado escrito para a máquina. Sem ela, o Gravador só repete os cliques e só falha se não achar algum botão. Um login que abrisse a página errada poderia passar.
3. Falhou o TA-04, no passo 18 de 19 (Click em Finish). O sobrenome foi parar no campo First Name, o Last Name ficou vazio e a loja não avançou. A automação não percebeu as fotos iguais nos produtos: o TA-01 só confere o título "Products" e o TA-03 só confere o número do carrinho.
4. Vale automatizar o que se repete muito e tem resultado claro, como o login e a compra a cada versão nova. O teste manual é melhor para o que depende do olhar e para descobrir coisas não previstas, como notar que a foto do produto está errada.
5. Os arquivos poderiam ser importados e reproduzidos a cada versão, sem refazer nada à mão. Se um teste que passava falhasse, a equipe já saberia em qual passo a versão nova quebrou.
