# FIT IA - Assistente Fitness Inteligente

Um assistente de inteligência artificial especializado em fitness, nutrição e treinamento. O FIT IA utiliza **RAG (Retrieval-Augmented Generation)**, **agentes especializados** e **ferramentas MCP** para fornecer recomendações personalizadas e baseadas em conhecimento científico.

## Funcionalidades Principais

- **Chat Inteligente com RAG**: Respostas contextualizadas baseadas em uma base de conhecimento fitness especializada
- **Agente de Nutrição**: Análise nutricional e criação de planos alimentares personalizados
- **Agente de Treinamento**: Criação de planos de treino e análise de exercícios
- **Cálculo de Macros**: Calcula automaticamente necessidades de macronutrientes baseado em perfil
- **Acompanhamento de Progresso**: Monitora evolução de peso e medidas
- **Busca na Base de Conhecimento**: Consulta informações sobre fitness, nutrição e treino

## Como Começar

### Pré-requisitos

- Python 3.9+
- Chave de API do [OpenRouter](https://openrouter.ai) (para acesso a modelos via OpenAI)

### Instalação

1. **Clone ou baixe o repositório**

2. **Abra o notebook** `FIT_IA.ipynb` em um ambiente Jupyter/VS Code

3. **Instale as dependências** (célula 1):
   ```python
   pip install openai chromadb sentence-transformers pydantic
   pip install langchain langchain-openai langchain-community langchain-core
   pip install fastmcp python-a2a
   ```

4. **Configure sua chave de API** (célula 3):
   - Acesse [OpenRouter](https://openrouter.ai)
   - Copie sua chave de API
   - Substitua `"OPENROUTER_APY_KEY"` no notebook pela sua chave

5. **Execute as células** sequencialmente

## Estrutura do Projeto

| Componente | Descrição |
|---|---|
| **FitnessKnowledgeBase** | Base de dados vetorial com informações sobre fitness, nutrição e treino |
| **FitnessRAGSystem** | Sistema RAG que recupera informações relevantes e gera respostas |
| **NutritionAgent** | Agente especializado em nutrição esportiva |
| **TrainerAgent** | Agente especializado em treinamento físico |
| **FITIACoordinator** | Agente coordenador que roteia requisições para os agentes corretos |
| **MCP Tools** | Ferramentas utilitárias (análise de hábitos, cálculo de macros, progresso) |

## Exemplos de Uso

```python
# Iniciando o chat
run_fit_ia_chat()
```

### Exemplos de Perguntas

**Nutrição:**
- "Tenho 1,63m e 45kg, qual dieta para ganhar peso?"
- "Quantas calorias preciso consumir para emagrecer?"
- "Qual a melhor fonte de proteína?"

**Treinamento:**
- "Faça um treino leve de 20 minutos"
- "Como fazer um supino corretamente?"
- "Qual melhor exercício para perna?"

**Cálculos:**
- "Calcule meus macros para ganho muscular"
- "Qual meu metabolismo basal?"

**Progresso:**
- "Comecei com 55kg, agora 63kg em 30 dias"
- "Acompanhe meu progresso"

## Arquitetura

```
┌─────────────────────────────┐
│   Interface de Chat         │
└──────────────┬──────────────┘
               │
┌──────────────▼──────────────┐
│  FITIACoordinator (Agente)  │
└──────────────┬──────────────┘
               │
       ┌───────┼───────┬──────────┐
       │       │       │          │
   ┌───▼──┐ ┌──▼──┐ ┌─▼────┐ ┌──▼──────┐
   │ RAG  │ │MCP  │ │Agent │ │ History │
   │      │ │Tools│ │      │ │         │
   └───┬──┘ └──┬──┘ └─┬────┘ └──┬──────┘
       │       │      │         │
       └───────┴──────┴─────────┘
              │
       ┌──────▼──────────┐
       │ FitnessKnowledge│
       │      Base       │
       └─────────────────┘
```

## Base de Conhecimento

A base contém informações sobre:

- ✅ Princípios básicos de fitness
- ✅ Somatotipos (ectomorfo, mesomorfo, endomorfo)
- ✅ Macronutrientes essenciais
- ✅ Tipos de treino por objetivo (hipertrofia, força, emagrecimento)

## 🔧 Configuração Avançada

### Mudar o Modelo LLM

No notebook, célula 3, altere:
```python
model="openai/gpt-4o-mini",  # Altere para outro modelo disponível
```

### Usar Embeddings Locais

Se quiser usar embeddings localmente sem custos de API:
```python
embeddings = HuggingFaceEmbeddings(model_name="all-MiniLM-L6-v2")
```

### Persistência de Dados

A base vetorial é persistida em `./chroma_fitness_db` e carregada automaticamente em sessões futuras.

## Contribuições

Contribuições são bem-vindas! Você pode:
- Adicionar mais documentos à base de conhecimento
- Implementar novos agentes especializados
- Melhorar a detecção de intenção
- Adicionar suporte a múltiplas idiomas

## Licença

Este projeto está disponível sob licença MIT.

## Aviso Legal

- **Não substitui aconselhamento profissional**: Sempre consulte um médico, nutricionista ou personal trainer certificado antes de iniciar dietas ou programas de treinamento
- **Uso responsável**: As recomendações são baseadas em conhecimento geral e não substituem avaliação profissional personalizada
- **Custos de API**: O uso de OpenRouter pode gerar custos, verifique os limites de sua conta

## Suporte

Para dúvidas ou problemas:
- Verifique se todas as bibliotecas foram instaladas
- Confirme que sua chave de API é válida
- Verifique sua conexão com a internet
- Consulte a documentação do [OpenRouter](https://openrouter.ai/docs)

---

**Desenvolvido com ❤️ para a comunidade fitness**

💪 **Mantenha a consistência, os resultados vêm!**
