# Detecção de Rosto
Visão Computacional com OpenCV: Detecção de Rosto


OBJETIVO DA ATIVIDADE

Esta atividade tem como objetivo aplicar os conceitos de Visão Computacional utilizando a biblioteca OpenCV em um ambiente Python, explorando as etapas para detecção de objetos com modelos prétreinados.

Objetivos específicos:

- Manipular imagens digitais, compreendendo sua representação como arrays e realizando operações básicas como conversão de cores.
- Utilizar classificadores em cascata (Haar Cascades) para detectar objetos.

# Visão Computacional com OpenCV: Detecção de Rosto

Nesta prática, você utilizará um ambiente de programação Python, como o Google Colab.

Antes de construir sistemas complexos de Visão Computacional, é importante dominar os fundamentos. Aprenderemos a usar modelos pré-treinados para detectar objetos de interesse, como faces.

OBJETIVO DA ATIVIDADE

Aplicar os conceitos de Visão Computacional utilizando a biblioteca OpenCV em um ambiente Python, explorando as etapas para detecção de objetos com modelos prétreinados.

Objetivos específicos:
- Manipular imagens digitais, compreendendo sua representação como arrays e realizando operações básicas como conversão de cores.
- Utilizar classificadores em cascata (Haar Cascades) para detectar objetos

DESAFIO PRÁTICO

Nesta atividade, você irá aplicar os conceitos estudados em uma aplicação prática. O objetivo é construir um detector de imagem.
Você utilizará um ambiente de programação Python com notebooks (como o Google Colab). O desafio consiste em executar e, principalmente, compreender o passo a passo detalhado em cada célula. Siga as orientações, execute os códigos, analise os resultados e qualquer dúvida procure seu professor.

O seu notebook e a sua análise final devem, no mínimo, conter:

1. A execução bem-sucedida de todas as células de código, com todas as saídas e imagem de resultado visível.
2. Células de texto (Markdown) adicionadas por você com breves conclusões ou observações após cada etapa principal.
3. A imagem de saída final que contenha as detecções de faces.

ORIENTAÇÕES TÉCNICAS

Na construção do seu notebook, se aplicável:

| Etapa | Ações mínimas requeridas | Funções/Ferramentas-chave |
| --- | --- | --- |
| Carregamento e Análise Básica | Ler uma imagem do disco. | cv2.imread, .shape, .dtype, cv2.cvtColor, plt.imshow |
|    | Verificar suas dimensões (altura, largura, canais). |   |
|     | Converter o padrão de cor (BGR para RGB) para exibição. |     |
| Detecção de Objetos | Carregar um classificador pré-treinado (HaarCascade). | cv2.CascadeClassifier detectMultiScale cv2.rectangle |
|    | Executar a detecção de objetos (ex: faces) na imagem. |     |
|    | Desenhar retângulos (bounding boxes) sobre os objetos detectados. |    |
| Validação e Documentação | Documentar observações e conclusões em células Markdown. | Células de texto Markdown |

DICAS

Para facilitar sua pesquisa e aprendizado durante a prática, fique de olho em algumas

dicas:

1. Consulte a Documentação: Tenha o hábito de pesquisar na documentação oficial do OpenCV e do Matplotlib quando tiver dúvidas sobre uma função ou seus parâmetros. Tutoriais e vídeos são ótimos recursos complementares.
2. Funções Essenciais (cvtColor e imread): Estas são as portas de entrada para quase todas as operações. Familiarize-se com o carregamento de imagens e, principalmente, com a conversão entre os espaços de cor mais comuns: BGR, RGB e Escala de Cinza (GRAY).
3. A Importância da Visualização: Use plt.imshow() constantemente para ver o resultado de cada etapa do processamento. Para destacar suas detecções, familiarize-se com as funções de desenho como cv2.rectangle()
4. Experimente com os Parâmetros: A melhor forma de aprender é testando. Altere os valores em funções como cv2.GaussianBlur() (o tamanho do kernel), cv2.Canny() (os limiares) e detectMultiScale() (scaleFactor, minNeighbors). 

Anote como cada mudança impacta o resultado final.
