# 1. Instalação do StackGres Operator com Helm

## 1.1 Pré-requisitos

Antes de começar a instalação do StackGres Operator, certifique-se de que o ambiente atenda aos seguintes requisitos:

- [ ] **kubectl configurado:** Garanta que o kubectl esteja configurado para interagir com o cluster k3s.
- [ ] **Helm instalado:** [Instruções de instalação do Helm](https://helm.sh/docs/intro/install/).


## 1.2 Instalação do StackGres Operator

* Adicione o stackgres-charts no repositório

  `helm repo add stackgres-charts https://stackgres.io/downloads/stackgres-k8s/stackgres/helm/`

* Criação do Arquivo values.yaml

   Crie um arquivo `stackgres.values.yaml` para personalizar as configurações do StackGres referente ao PostgreSQL.
   
* Executar o comando de instalação do stackgres

  `export KUBECONFIG=/etc/rancher/k3s/k3s.yaml`

  `helm install --create-namespace --namespace stackgres-system stackgres-operator stackgres-charts/stackgres-operator`
  
  `kubectl create -f stackgres.values.yaml --namespace stackgres-system`

  


## 1.3 Verificação do StackGres Operator

Após a instalação, verifique se o StackGres Operator está em execução corretamente:


  `kubectl get pods -n stackgres-system`

A saída deve mostrar os pods relacionados ao StackGres Operator, indicando que a instalação foi bem-sucedida.

## 1.4 Acessando o Banco de dados PostgreSQL do StackGres

 `kubectl exec -ti "$(kubectl get pod --selector app=StackGresCluster,stackgres.io/cluster=true,role=master -o name)" -c postgres-util -- psql`

## 1.5 Ao acessar o PostgreSQL crie seu banco de dados com seu usuário e senha;

  EXEMPLO:
  
    CREATE DATABASE decidim;

    CREATE USER usuariododecidim WITH PASSWORD 'senhadodecidim';

    GRANT ALL PRIVILEGES ON DATABASE decidim TO usuariododecidim;

    GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA public TO usuariododecidim;

    ALTER DATABASE decidim OWNER TO usuariododecidim;
    
    
## 1.6 Abrindo o banco de dados que foi configurado para o decidim:

    kubectl exec -ti "$(kubectl get pod --selector app=StackGresCluster,stackgres.io/cluster=true,role=master -o name)" -c postgres-util -- psql -U usuariododecidim -d decidim

## 1.7 Desinstalar os recursos do Stackgres adicionados:

  `helm repo remove stackgres-charts`

  `helm uninstall --namespace stackgres-system stackgres-operator`

  `kubectl delete sgclusters.stackgres.io postgresql --namespace stackgres-system`


# 2. Recursos Adicionais

- [Documentação Oficial do StackGres](https://stackgres.io/)
- [Repositório Helm do StackGres](https://github.com/krishanmarco/stackgres/blob/main/README.md)

# 3. Próximos Passos

A próxima etapa é explorar a configuração do GitOps com o FluxCD. Consulte a próxima seção para mais detalhes.