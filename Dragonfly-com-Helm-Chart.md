# 1. Instalação do Dragonfly Operator com Helm

## 1.1  Pré-requisitos

  Antes de começar a instalação do Dragonfly Operator, verifique se o ambiente atende aos seguintes requisitos:

- **kubectl configurado:** Garanta que o kubectl esteja configurado para interagir com o cluster k3s.


## 1.2 Instalação do Dragonfly Operator
    
* Criação do Arquivo dragonfly.values.yaml

   Crie um arquivo dragonfly.values.yaml para personalizar as configurações do dragonfly.

* Instale o Dragonfly Operator usando Helm:

   `export KUBECONFIG=/etc/rancher/k3s/k3s.yaml`

   `VERSION=v1.15.0`

   `helm repo add dragonfly https://dragonflyoss.github.io/helm-charts/`
   
   `helm install --create-namespace --namespace dragonfly-system dragonfly dragonfly/dragonfly -f dragonfly.values.yaml`

## 1.3 Verificação do Dragonfly 

Após a instalação, verifique se o Dragonfly Operator está em execução corretamente:


  `kubectl get pods -n dragonfly-system`


A saída deve mostrar os pods relacionados ao Dragonfly Operator, indicando que a instalação foi bem-sucedida.

## 1.4 Desinstalar os recursos do Dragonfly adicionados:

  `helm repo remove dragonfly`

  `helm uninstall --namespace dragonfly-system dragonfly`

# 2. Recursos Adicionais

- [Documentação Oficial do Dragonfly](https://www.dragonflydb.io/docs/getting-started/kubernetes-operator)
- [Repositório Helm do Dragonfly](https://github.com/dragonflydb/dragonfly/pkgs/container/dragonfly%2Fhelm%2Fdragonfly)

# 3. Próximos Passos

O próximo passo é aplicar os mesmos princípios à instalação do StackGres Operator usando a Helm chart. Consulte a próxima seção para detalhes adicionais.