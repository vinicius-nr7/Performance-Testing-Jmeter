# JMeter Test Plan

Este diretório contém um exemplo simples de projeto de automação de testes de performance com JMeter.

## O que está incluído

- `sample_test_plan.jmx` - um teste básico de carga para `https://example.com`
- boas práticas para um projeto profissional
- orientações para executar e gerar resultados

## Como usar

1. Instale o Apache JMeter: https://jmeter.apache.org/
2. Abra o JMeter e carregue `jmeter/sample_test_plan.jmx`.
3. Ajuste o URL no HTTP Request para sua aplicação ou API real.
4. Execute o plano de testes.
5. Salve os resultados em `results/` e use o dashboard principal como referência.

## Recomendações profissionais

- Dê nomes claros aos elementos do JMeter (Thread Group, Sampler, Listener).
- Use variáveis JMeter para separar dados de teste e tornar o script reutilizável.
- Gere relatórios em CSV, XML ou HTML para análise e apresentação.
- Documente o objetivo do teste no `README.md` principal.
