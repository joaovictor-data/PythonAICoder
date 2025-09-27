# Python AI Coder 🤖

Um assistente de IA especializado em programação Python, desenvolvido para ajudar desenvolvedores iniciantes com suas dúvidas de programação de forma clara, precisa e útil.

## 📖 Sobre o Projeto

O **Python AI Coder** é uma aplicação web interativa construída com Streamlit que utiliza a API da Groq para fornecer respostas inteligentes sobre programação Python. O projeto foi especialmente desenvolvido para atender às necessidades de programadores iniciantes, oferecendo explicações didáticas, exemplos de código comentados e referências à documentação oficial.

## 🎯 Propósito

O principal objetivo deste assistente é:

- **Democratizar o aprendizado de Python**: Oferecer suporte gratuito e acessível para iniciantes
- **Acelerar o desenvolvimento**: Reduzir o tempo gasto pesquisando soluções básicas
- **Melhorar a qualidade do código**: Ensinar boas práticas através de exemplos comentados
- **Conectar teoria e prática**: Fornecer tanto explicações conceituais quanto implementações práticas

## ⚡ Funcionalidades

### 🔍 Respostas Estruturadas
Cada resposta do assistente segue uma estrutura padronizada:
- **Explicação Clara**: Conceitos explicados de forma didática
- **Exemplo de Código**: Código Python funcional e bem comentado  
- **Detalhes do Código**: Explicação linha por linha da implementação
- **Documentação de Referência**: Links para documentação oficial

### 🎨 Interface Intuitiva
- Interface web responsiva construída com Streamlit
- Chat interativo em tempo real
- Histórico de conversas durante a sessão

## 🚀 Como Usar

### Pré-requisitos

- Conda instalado em sua máquina
- Conta na [Groq](https://console.groq.com/) para obter API Key

### Instalação e Configuração

1. **Abra o terminal ou prompt de comando**, navegue até a pasta com os arquivos baixados:
   ```bash
   cd caminho_da_pasta
   ```

2. **Execute o comando abaixo para criar um ambiente virtual**:
   ```bash
   conda create --name nome_do_ambiente_virtual_desejado python=3.13
   ```
   > A versão do Python que está instalada em sua máquina

3. **Instale pip e as dependências**:
   ```bash
   conda install pip
   ```

4. **Em seguida**:
   ```bash
   pip install -r requirements.txt
   ```
   > Para instalar todas as dependências

5. **Por fim execute**:
   ```bash
   streamlit run python_ai_coder
   ```

### Configuração da API Groq

1. **Crie sua conta** no Groq
2. **Crie uma API** no campo API Keys
3. **Assim que criada, copie e guarde** para utilizá-la mais tarde
4. **Na aba playground** selecione o modelo `openai/gpt-oss-20b` (o que foi utilizado neste projeto)
5. **Insira sua API** no campo correspondente do site "insira sua API Key Groq" ao executar o Streamlit

### Para Testes

Experimente os seguintes prompts:

- Como crio uma função em Python?
- Qual a sintaxe do loop for em Python?
- Como declaro uma variável em Python?

### Para Sair do Ambiente Virtual

```bash
conda deactivate
```

### Para Excluir o Ambiente

```bash
conda remove --name nome_do_ambiente --all
```

## 🛠️ Tecnologias Utilizadas

- **Python 3.13**: Linguagem principal
- **Streamlit**: Framework para interface web
- **Groq API**: Serviço de IA para geração de respostas
- **Conda**: Gerenciamento de ambientes virtuais

## 📝 Estrutura do Projeto

```
python_ai_coder/
│
├── python_ai_coder.py    # Aplicação principal
├── requirements.txt      # Dependências do projeto
├── LEAIME.txt           # Instruções de instalação
└── README.md            # Documentação do projeto
```

## 🤝 Contribuições

Este projeto faz parte do **Curso Gratuito Fundamentos de Linguagem Python da Data Science Academy**. 

## ⚠️ Avisos Importantes

- **Verificação Necessária**: A IA pode cometer erros. Sempre verifique as respostas fornecidas
- **Uso Educacional**: Este projeto é destinado ao aprendizado e desenvolvimento de habilidades




**Python AI Coder** - Seu assistente pessoal para aprender Python! 🐍✨
