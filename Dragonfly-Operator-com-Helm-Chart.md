# 1. Instalação do Dragonfly Operator com Helm

## 1.1  Pré-requisitos

  Antes de começar a instalação do Dragonfly Operator, verifique se o ambiente atende aos seguintes requisitos:

- **kubectl configurado:** Garanta que o kubectl esteja configurado para interagir com o cluster k3s.


## 1.2 Instalação do Dragonfly Operator

* Adicione o repositório Helm do Dragonfly:

    
   `` helm repo add dragonfly https://charts.dragonflydb.io``
    ``helm repo update``
    

* Instale o Dragonfly Operator usando Helm:

  
   ` helm install dragonfly-operator dragonfly/dragonfly-operator`
    

* Aguarde até que o operador seja implantado. Use o seguinte comando para verificar o status:

   
   `kubectl get deployments -n dragonfly-system`
   

   Verifique se o número de réplicas é igual ao esperado.

## 1.3 Verificação do Dragonfly Operator

Após a instalação, verifique se o Dragonfly Operator está em execução corretamente:


  `kubectl get pods -n dragonfly-system`


A saída deve mostrar os pods relacionados ao Dragonfly Operator, indicando que a instalação foi bem-sucedida.

# 2. Documentação do Progresso

Documente informações relevantes sobre a instalação do Dragonfly Operator. Inclua detalhes sobre quaisquer configurações específicas realizadas, problemas encontrados e soluções aplicadas.

# 3. Configurações Adicionais (Opcional)

Se necessário, explique como fazer configurações adicionais no Dragonfly Operator usando a Helm chart. Pode incluir personalizações específicas, ajustes de recursos ou configurações de segurança.

# 4. Recursos Adicionais

- [Documentação Oficial do Dragonfly](https://www.dragonflydb.io/docs/getting-started/kubernetes-operator)
- [Repositório Helm do Dragonfly](https://github.com/dragonflydb/dragonfly/pkgs/container/dragonfly%2Fhelm%2Fdragonfly)

# 5. Próximos Passos

O próximo passo é aplicar os mesmos princípios à instalação do StackGres Operator usando a Helm chart. Consulte a próxima seção para detalhes adicionais.

Continue documentando cada passo, fornecendo exemplos de comandos, screenshots e considerações importantes. Isso garantirá que a equipe tenha uma referência detalhada para cada etapa do processo.