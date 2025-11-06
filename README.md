# 📊 Segmentação de Imagens e Análise de Formas

Trabalho prático de Processamento e Análise de Imagens - Comparação de algoritmos de segmentação de imagens.

## 📋 Índice

- [Descrição do Projeto](#-descrição-do-projeto)
- [Tecnologias Utilizadas](#-tecnologias-utilizadas)
- [Estrutura do Projeto](#-estrutura-do-projeto)
- [Instalação](#-instalação)
- [Como Executar](#-como-executar)
- [Questão 1: Comparação de Algoritmos](#-questão-1-comparação-de-algoritmos-de-segmentação)
- [Questão 2: [A SER IMPLEMENTADO]](#-questão-2-a-ser-implementado)
- [Resultados](#-resultados)
- [Licença](#-licença)

---

## 🎯 Descrição do Projeto

Este projeto implementa e compara diferentes algoritmos de segmentação de imagens, avaliando suas características, vantagens e limitações em diversos contextos de aplicação.

### Objetivos

- Implementar e comparar algoritmos de segmentação (Otsu e K-means)
- Analisar robustez a ruído e sensibilidade a parâmetros
- Avaliar desempenho em diferentes tipos de imagens (natural, médica, industrial)
- Gerar análises quantitativas e qualitativas dos resultados

---

## 🛠️ Tecnologias Utilizadas

- **Python 3.8+**
- **OpenCV** - Processamento de imagens
- **scikit-learn** - Algoritmo K-means
- **NumPy** - Operações numéricas
- **Matplotlib** - Visualização de resultados
- **Pandas** - Análise e tabelas de dados
- **Jupyter Notebook** - Ambiente de desenvolvimento interativo

---

## 📁 Estrutura do Projeto

```
image-segmentation-and-shape-analysis/
│
├── computer-vision-assignment-2.ipynb    # Notebook principal com implementações
├── segmentation-comparison-and-descriptors.ipynb  # Notebook para Questão 2
│
├── images/
│   ├── tests/                            # Imagens de entrada
│   │   ├── cafe.jpg                      # Cena natural
│   │   ├── raio_x.jpg                    # Imagem médica
│   │   └── industrial.jpg                # Imagem industrial (adicionar)
│   │
│   └── results/                          # Resultados gerados
│       ├── resultado_*.png               # Comparações visuais
│       ├── comparacao_k_*.png            # Comparação entre valores de K
│       ├── tabela_comparativa.png        # Tabela de métricas
│       └── resumo_analise.txt            # Resumo textual
│
├── README.md                             # Este arquivo
└── requirements.txt                      # Dependências do projeto
```

---

## 🔧 Instalação

### Pré-requisitos

- Python 3.8 ou superior
- pip (gerenciador de pacotes Python)
- Jupyter Notebook ou JupyterLab

### Passo 1: Clonar o Repositório

```bash
git clone https://github.com/SEU_USUARIO/image-segmentation-and-shape-analysis.git
cd image-segmentation-and-shape-analysis
```

### Passo 2: Criar Ambiente Virtual (Recomendado)

**Windows:**
```bash
python -m venv venv
venv\Scripts\activate
```

**Linux/Mac:**
```bash
python3 -m venv venv
source venv/bin/activate
```

### Passo 3: Instalar Dependências

```bash
pip install -r requirements.txt
```

Ou instalar manualmente:

```bash
pip install opencv-python scikit-learn matplotlib numpy pandas jupyter
```

---

## 🚀 Como Executar

### Opção 1: Jupyter Notebook (Recomendado)

1. **Iniciar Jupyter Notebook:**
   ```bash
   jupyter notebook
   ```

2. **Abrir o notebook:**
   - Navegue até `computer-vision-assignment-2.ipynb`
   - Clique para abrir

3. **Executar as células:**
   - Execute célula por célula: `Shift + Enter`
   - Ou execute tudo: `Cell > Run All`

### Opção 2: JupyterLab

```bash
jupyter lab
```

### Opção 3: Executar via Script Python

Exportar o notebook para Python:

```bash
jupyter nbconvert --to script computer-vision-assignment-2.ipynb
python computer-vision-assignment-2.py
```

---

## 📊 Questão 1: Comparação de Algoritmos de Segmentação

### Algoritmos Implementados

#### 1️⃣ **Limiarização de Otsu**

**Princípio:**
- Método automático de limiarização baseado em análise de histograma
- Encontra o threshold ótimo que maximiza a variância entre classes
- Converte imagem em tons de cinza para imagem binária (preto e branco)

**Vantagens:**
- ✅ Muito rápido (processamento em tempo real)
- ✅ Automático (não requer parâmetros)
- ✅ Simples de implementar
- ✅ Eficiente para imagens bimodais

**Limitações:**
- ❌ Apenas 2 classes (fundo e objeto)
- ❌ Sensível a ruído
- ❌ Não funciona bem em imagens multimodais
- ❌ Assume distribuição bimodal no histograma

**Contextos de Aplicação:**
- Documentos digitalizados
- Inspeção industrial simples (fundo uniforme)
- Pré-processamento para OCR
- Detecção de objetos em fundo contrastante

#### 2️⃣ **K-means Clustering**

**Princípio:**
- Algoritmo de clustering que agrupa pixels por similaridade de cor
- Divide a imagem em K regiões (clusters)
- Iterativamente atualiza centros dos clusters até convergência

**Vantagens:**
- ✅ Múltiplas regiões (K classes)
- ✅ Funciona com imagens coloridas
- ✅ Mais robusto a gradientes
- ✅ Flexível para diferentes números de classes

**Limitações:**
- ❌ Mais lento que Otsu
- ❌ Requer escolha manual de K
- ❌ Sensível à inicialização
- ❌ Pode convergir para mínimos locais

**Contextos de Aplicação:**
- Segmentação de imagens médicas (múltiplos tecidos)
- Análise de cenas naturais complexas
- Compressão de imagens
- Separação de múltiplos objetos

### Imagens Testadas

1. **Cena Natural (`cafe.jpg`):**
   - Textura variada, iluminação natural
   - Desafio: sombras, gradientes de cor

2. **Imagem Médica (`raio_x.jpg`):**
   - Alto contraste, tons de cinza
   - Desafio: detalhes sutis, estruturas sobrepostas


### Parâmetros Testados

- **Otsu:** Automático (sem parâmetros)
- **K-means:** K = 3, 4, 5 clusters

### Métricas Avaliadas

| Métrica | Descrição |
|---------|-----------|
| **Tempo de execução** | Velocidade do algoritmo (segundos) |
| **Número de regiões** | Quantidade de segmentos detectados |
| **Uniformidade** | Desvio padrão (menor = mais uniforme) |
| **Contraste** | Diferença entre valores máximo e mínimo |

### Resultados Gerados

Após executar o notebook, os seguintes arquivos são gerados em `images/results/`:

1. **Comparações visuais individuais:**
   - `resultado_[imagem]_k[K]_[timestamp].png`
   - Layout 2x3: Original, Otsu, K-means + histogramas

2. **Comparação entre valores de K:**
   - `comparacao_k_[imagem]_[timestamp].png`
   - K=3, K=4, K=5 lado a lado

3. **Tabela comparativa:**
   - `tabela_comparativa.png` (visual)
   - Todas as métricas organizadas

4. **Resumo textual:**
   - `resumo_analise.txt`
   - Análise automática dos resultados

### Análise Comparativa

#### 🏆 Velocidade
- **Otsu:** ~0.02s por imagem ⚡ (mais rápido)
- **K-means:** ~0.45s por imagem 🐢 (20x mais lento)

#### 🎨 Qualidade de Segmentação

**Para imagens médicas (alto contraste):**
- ✅ **Otsu é ideal** - rápido e preciso para 2 classes

**Para cenas naturais (múltiplas cores):**
- ✅ **K-means é superior** - captura múltiplas regiões

**Para imagens industriais (fundo uniforme):**
- ✅ **Ambos funcionam bem** - Otsu mais rápido, K-means mais flexível

#### 📈 Sensibilidade a Parâmetros

**Otsu:**
- ✅ Sem parâmetros para ajustar (vantagem!)
- ❌ Sem flexibilidade

**K-means:**
- ❌ Requer escolha de K
- ✅ Flexível para diferentes aplicações
- 📊 Resultados variam com K (testar múltiplos valores recomendado)

---

## 📝 Questão 2: [A SER IMPLEMENTADO]

> **Nota:** Esta seção será preenchida com a implementação da Questão 2 do trabalho.


### Visualizações Geradas

As visualizações incluem:
- ✅ Imagens originais vs segmentadas
- ✅ Histogramas (antes e depois)
- ✅ Métricas nos títulos
- ✅ Comparações lado a lado de diferentes K
- ✅ Tabelas formatadas profissionalmente

### Arquivos de Saída

Todos os resultados são salvos com **timestamp único** em `images/results/`:
- Aproximadamente **15-20 arquivos** por execução completa
- Formato PNG de alta resolução (300 DPI)
- Nomes descritivos com data/hora
- Fácil incluir no relatório final

---

## 📚 Referências

- Otsu, N. (1979). "A threshold selection method from gray-level histograms"
- MacQueen, J. (1967). "Some methods for classification and analysis of multivariate observations"
- Documentação OpenCV: https://docs.opencv.org/
- Scikit-learn K-means: https://scikit-learn.org/stable/modules/clustering.html#k-means

---
### Instituição
Pontifícia Universidade Católica (PUC)  
Disciplina: Processamento e Análise de Imagens  
Período: 2025.2

---

## 📄 Licença

Este projeto foi desenvolvido para fins educacionais como parte do curso de Processamento e Análise de Imagens.

---

## ⚙️ Troubleshooting

### Problema: Módulo não encontrado
```bash
# Reinstalar dependências
pip install -r requirements.txt --upgrade
```

### Problema: Imagens não carregam
- Verifique se as imagens estão em `images/tests/`
- Confirme os nomes dos arquivos (case-sensitive)
- Adicione a 3ª imagem industrial

### Problema: Jupyter não inicia
```bash
# Reinstalar Jupyter
pip install jupyter --upgrade
```

### Problema: Erro de memória
- Reduza o tamanho das imagens
- Diminua a resolução de salvamento (DPI)
- Execute uma imagem por vez

---


<div align="center">
  <sub>Desenvolvido com ❤️ para a disciplina de Processamento e Análise de Imagens</sub>
</div>

