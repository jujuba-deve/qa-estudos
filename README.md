# QA Estudos

Repositório de estudos de **Quality Assurance (QA)** e testes de software, mantido por Adão Souza, estudante de Engenharia de Software na Estácio (5/9), em busca de uma oportunidade de estágio em QA.

## Objetivo

Registrar, com rigor e honestidade, a construção da minha base em qualidade de software: fundamentos, elaboração de casos de teste (*test cases*), registro de defeitos (*bug reports*), testes funcionais e exploratórios e testes de regressão (*regression*).

## Conteúdo

- **Casos de teste** — cenários escritos com pré-condições, passos, resultado esperado e resultado obtido.
- **Bug reports** — registros de defeitos com passos de reprodução, comportamento esperado e comportamento observado.
- **Anotações de estudo** — resumos dos fundamentos estudados.

## Exemplo de caso de teste

### TC-001 — Login com senha vazia

- **Pré-condição:** usuário na tela de login, com e-mail válido preenchido.
- **Passos:**
  1. Deixar o campo de senha vazio.
  2. Clicar em "Entrar".
- **Resultado esperado:** o sistema exibe mensagem de campo obrigatório e não realiza o login.
- **Resultado obtido:** *(preenchido após a execução)*
- **Status:** aguardando execução

> O resultado esperado é definido **antes** da execução. Sem isso, não há critério objetivo para decidir se o comportamento observado é correto ou é um defeito.

## Modelo de bug report

- **Título:** resumo claro do defeito.
- **Ambiente:** sistema, navegador e versão, quando aplicável.
- **Passos para reproduzir:** sequência numerada e mínima.
- **Resultado esperado:** o que deveria acontecer.
- **Resultado obtido:** o que aconteceu de fato.
- **Evidências:** captura de tela ou vídeo, quando possível.
- **Severidade:** impacto do defeito para o usuário.

## Autor

Adão Souza — Curitiba/PR. Estágio presencial, híbrido ou remoto.
