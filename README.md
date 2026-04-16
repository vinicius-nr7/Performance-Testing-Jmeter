# Projeto de Automação de Testes e Performance com JMeter

Este repositório foi preparado como um exemplo profissional e simples para apresentar ao recrutador.
Ele mostra como estruturar um projeto de automação de testes de performance com JMeter e como manter os resultados organizados.

## 📌 O que este projeto apresenta

- Dashboard estático de apresentação em `index.html` e `content/`.
- Estrutura de projeto clara para `jmeter/`, `results/`, `content/` e arquivos de documentação.
- Exemplo de plano de teste JMeter em `jmeter/sample_test_plan.jmx`.
- Instruções práticas para rodar localmente e subir para o GitHub.

## 📁 Estrutura do projeto

- `index.html` - dashboard de visualização.
- `content/css/` - estilos CSS.
- `content/js/` - scripts de gráficos e interações.
- `content/pages/` - exemplos de páginas internas de métricas.
- `statistics.json` - dados de exemplo para relatórios.
- `jmeter/` - scripts JMeter (`.jmx`) e instruções.
- `results/` - local para salvar resultados e relatórios gerados.
- `.gitignore` - arquivo de exclusão de arquivos temporários e resultados gerados.

## 🔧 Como usar este projeto com JMeter

1. Instale o Apache JMeter: https://jmeter.apache.org/
2. Abra o JMeter e carregue `jmeter/sample_test_plan.jmx`.
3. Ajuste o domínio, caminho e parâmetros do HTTP Request para sua aplicação ou API.
4. Execute o plano de teste.
5. Salve os resultados em `results/` usando o listener apropriado.
6. Use os dados gerados para construir relatórios ou alimentar o dashboard.

### O que modificar para tornar profissional

- Atualize `jmeter/sample_test_plan.jmx` para sua aplicação real.
- Use variáveis JMeter e `User Defined Variables` para separar dados de teste.
- Adicione listeners como `View Results Tree`, `Summary Report`, `Aggregate Report` e exporte CSV.
- Documente o objetivo e os resultados no `README.md`.

## ✅ Como subir este projeto para o GitHub

### 1. Configurar Git localmente

Abra o PowerShell e execute:

```powershell
cd "c:\Users\Vinicius Rodrigues\Logfinal2"
git init
git add .
git commit -m "Inicial commit do projeto de automação e performance"
```

### 2. Criar o repositório no GitHub

#### Usando o site

1. Acesse https://github.com e faça login.
2. Clique em "New repository".
3. Informe:
   - Repository name: `Logfinal2` ou outro nome.
   - Description: `Exemplo de projeto de automação de testes de performance com JMeter.`
   - Visibility: `Public` ou `Private`.
4. Clique em "Create repository".

#### Usando GitHub CLI

```powershell
gh auth login
gh repo create Logfinal2 --public --source . --remote origin --push
```

### 3. Conectar o repositório local ao GitHub

Se você criou o repositório pelo site, copie a URL e execute:

```powershell
git remote add origin https://github.com/SEU_USUARIO/NOME_DO_REPO.git
git branch -M main
git push -u origin main
```

### 4. Confirmar no GitHub

- Abra o repositório no navegador.
- Verifique se `README.md`, `jmeter/` e `content/` estão presentes.

## 📝 Dicas para apresentação ao recrutador

- Explique o fluxo de ponta a ponta: planejamento JMeter, execução, coleta de resultados e apresentação.
- Mostre o `jmeter/sample_test_plan.jmx` como exemplo de boa organização.
- Destaque a estrutura do repositório e o uso de documentação.
- Se possível, inclua resultados reais ou imagens de relatórios.

## ✨ Conclusão

Este projeto agora tem uma estrutura profissional e simples para apresentação. Basta ajustar o plano JMeter à sua aplicação e subir ao GitHub seguindo os passos acima.
