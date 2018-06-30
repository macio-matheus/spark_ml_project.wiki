# Comandos básicos do HADOOP

Considerando que voce esta logado no master node.

Adicionar um arquivo local no cluster:
`hadoop fs -put nome_do_arquivo.ext`

Listar arquivos do cluster:
`hadoop fs -ls`

Remover arquivo do cluster:
`hadoop fs -rm nome_do_arquivo.ext`

# Jupiter Notebook + Google Cloud

Uma vez que voce tenha criado um cluster hadoop no google cloud, alem de conseguir acessar via SSH o cluster (pelo gcloud SDK), você pode instalar o pip e o jupyter notebook normalmente.

Inicie o servidor do jupyter em segundo plano:
`nohup jupyter notebook --ip=0.0.0.0 &`

Agora voce precisa liberar a porta do jupyter (8888) no gerenciamento de rede do google cloud:

![](https://github.com/macio-matheus/spark_ml_project/raw/master/wiki/criacao-regra-firewall.png)

![](https://github.com/macio-matheus/spark_ml_project/raw/master/wiki/gerenciamento-redes-gcloud.png)

Agora voce ja pode acessar via seu navegador a url do jupyter, lembrando de utilizar o IP do servidor:

![](https://github.com/macio-matheus/spark_ml_project/raw/master/wiki/jupyter.png)

# Acessar Spark do Google Cloud via Jupyter

Uma vez que voce conseguir acessar o jupyter notebook apontando pro cluster do gcloud, voce pode acessar o spark:

Instale o pacote findspark: 
`pip install findspark`

Agora abra um caderno python no jupyter e use o seguinte código para teste:
```python
import findspark
findspark.init()
import pyspark
import random
sc = pyspark.SparkContext(appName="Pi")
num_samples = 10
def inside(p):     
  x, y = random.random(), random.random()
  return x*x + y*y < 1
count = sc.parallelize(range(0, num_samples)).filter(inside).count()
pi = 4 * count / num_samples
print(pi)
```