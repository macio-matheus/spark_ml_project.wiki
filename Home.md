# Comandos básicos do HADOOP

Considerando que voce esta logado no master node.

Adicionar um arquivo local no cluster:
`hadoop fs -put nome_do_arquivo.ext`

Listar arquivos do cluster:
`hadoop fs -ls`

Remover arquivo do cluster:
`hadoop fs -rm nome_do_arquivo.ext`

# Jupiter Notebook + Google Cloud

Uma vez que voce tenha criado um cluster hadoop no google cloud, você pode instalar o pip e o jupyter notebook normalmente.

Inicie o servidor do jupyter em segundo plano:
`nohup jupyter notebook --ip=0.0.0.0 &`

Agora voce precisa liberar a porta do jupyter (8888) no gerenciamento de rede do google cloud:
