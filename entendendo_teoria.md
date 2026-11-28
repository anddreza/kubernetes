# O QUE É CONTAINER? 
O que é um container? Estamos falando de isolamento de recurso 
Recurso pode ser CPU, tudo que está dentro da máquina é CPU e memória 
Isolamento também pode ser a tabela de usuários
Não terá conflito com outros IP, os processos não interferem um no outro
Processo é (exemplo) tudo que está em execução 
Containers é isolamento
A casa é o computador
Cada VM tem seu próprio SO 
Container é somente isolamento, não está usando criando um VM 
 Cgroups ele vai ser responsável pelo isolamento de recurso e memória 
O namespace são módulos do kernel como o cgroup
namespace é isolamento de uma porrada de coisas

# O QUE É CONTAINER ENGINE? 
Docker engine 
Ele é responsável pela criação do container, verifica se o saudável está saudável, o container engine é essa a função dele
Ele vai trazer a ideia para o produto
Ele não conversa com o kernel
quem conversa com o kernel é CONTAINER RUNTIME 


# O QUE É CONTAINER RUNTIME
Especializado em se comunicar com o kernel
Executar os container
Garantir que o container esteja isolado
Preocupado com a execução com o container 
low level e high level

# O QUE É KUBERNETES? 
Orquestrador de container
Ele é responsável por controlar, gerenciar os container
Ele garante o bom funcionamento do container 
cluster com 10 máquinas, precisa de alguém para controlar (kubernetes)

# O QUE SÃO os workers e o control plane do Kubernetes? 

control plane: controlar o cluster, garantir a saúde, disponibiliza, capacidade, armazenar o estado do meu cluster, garantir a saude do meu cluster, garantir disponibilidade do meu cluster, 
workers: os nós, os caras que estão carregando, os nodes que estão carregando os nodes, armazenar o estado do meu cluster, carregando o piano
POSSO EXECUTAR MINHAS APPS no control plane? sim, é possível, é ideia deixar o control plane rodando somente as aplicações, deve rodar o gerenciamento do próprio kubernetes, porém não por default 
control plane tem tudo aquilo para gerenciar os clusters, carrega as aplicações: A forma mais simples de entender a diferença é: um container é a aplicação empacotada, enquanto um pod é a menor unidade de implantação no Kubernetes e serve como um "envelope" que abriga um ou mais containers.

# Quais os componentes do control plane do Kubernetes?
etcd vem por default, guarda as informações do kube APIserver
kube APIserver somente ele tem comunicação com o etcd, CENTRALIZAR tudo que acontece no server
kube Scheduler é o responsável para fazer o gerenciamento de cada um dos containers, é o controle responsável para onde alocar novos contêineres, de pod, de volume, também conversa com o kube scheduler
kube controller manager é o controlador que conversa com o kube APIserver

# Quais os componentes dos workers do Kubernetes?
KUBELET: é o agente do Kubernetes dentro do nó, todo e qualquer nó dentro do kubernetes vai ter ele, é o cara conversando com a API server, ele verifica se está precisando criar alguma coisa
KUBE PROXY: ele vai fazer a comunicação com o pods do resto do mundo, literalmente um proxy dentro do nó




# Quais as PORTAS TCP e UDP dos componentes do Kubernetes?
KUBE - API SERVER -> 6443 -> TCP
etcd -> 2378 - 2380 -> TCP
kube-scheduler -> 10251 -> TCP
kubelet -> 10250 -> TCP
kube-controller -> 10252 -> TCP
node part: 30000 - 32767 -> TCP
weave net: 6783-6784 -> TCP/UDP


# Introdução aos pods, replicar sets, deployments e service 
a menor unidade é pod, um pod pode ter um ou mais container

deployment -> 3 replicas, imagens ngnix
replica set 


# Rodando comando de autocomplete do Kubernetes
IA pediu para rodar essa sequência de comandos, porém eu já tinha instalado na máquina: 

- mkdir -p ~/.kube
- kubectl completion bash > ~/.kube/completion.bash.inc
- ls -l ~/.kube/completion.bash.inc


Tendo passado essa etapa foi executado então: 
- echo 'source "$HOME/.kube/completion.bash.inc"' >> ~/.bashrc
source ~/.bashrc
