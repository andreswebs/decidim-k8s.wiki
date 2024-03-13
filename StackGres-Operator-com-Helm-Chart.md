# 1. Instalação do StackGres Operator com Helm

## 1.1 Pré-requisitos

Antes de começar a instalação do StackGres Operator, certifique-se de que o ambiente atenda aos seguintes requisitos:

- [ ] **kubectl configurado:** Garanta que o kubectl esteja configurado para interagir com o cluster k3s.
- [ ] **Helm instalado:** [Instruções de instalação do Helm](https://helm.sh/docs/intro/install/).

## 1.2 Adição do Repositório Helm do StackGres

Adicione o repositório Helm do StackGres:

`helm repo add stackgres https://stackgres.github.io/charts/`

`helm repo update`


## 1.3 Instalação do StackGres Operator

* Instale o StackGres Operator usando Helm:

   
  ` helm install stackgres-operator stackgres/stackgres-operator`
   

* Aguarde até que o operador seja implantado. Use o seguinte comando para verificar o status:

 
   `kubectl get deployments -n stackgres-system`
 
   Verifique se o número de réplicas é igual ao esperado.

* Verificação do StackGres Operator

Após a instalação, verifique se o StackGres Operator está em execução corretamente:


`kubectl get pods -n stackgres-system`


A saída deve mostrar os pods relacionados ao StackGres Operator, indicando que a instalação foi bem-sucedida.

# 2. Configuração do values.yaml para o StackGres

## 2.1 Criação do Arquivo values.yaml

Crie um arquivo `stackgres.values.yaml` para personalizar as configurações do StackGres.

## 2.2 Aplicação das Configurações Personalizadas

Ao instalar o StackGres Operator, utilize o arquivo `values.yaml` personalizado:

helm install stackgres-operator stackgres/stackgres-operator -f path/to/stackgres.values.yaml

# 3. Recursos Adicionais

- [Documentação Oficial do StackGres](https://stackgres.github.io/)
- [Repositório Helm do StackGres](https://github.com/stackgres/charts)

# 5. Próximos Passos

A próxima etapa é explorar a configuração do GitOps com o FluxCD. Consulte a próxima seção para mais detalhes.

Continue documentando cada passo, fornecendo exemplos de comandos, screenshots e considerações importantes. Isso garantirá que a equipe tenha uma referência detalhada para cada etapa do processo.