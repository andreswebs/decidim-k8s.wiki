Bem-vindo à Wiki do Projeto Decidim com Kubernetes e GitOps! Este documento serve como guia abrangente para implementar o Decidim usando Kubernetes e adotando a prática de GitOps com o auxílio do FluxCD.

# Objetivo do Projeto

O principal objetivo deste projeto é estabelecer uma configuração eficiente para o Decidim, utilizando o Kubernetes e adotando uma abordagem GitOps. Para automatizar o gerenciamento de configurações e implantações, faremos uso do FluxCD. Assim, escolheremos tecnologias que se integrem de forma ideal com o Decidim e o Kubernetes. O Decidim é uma estrutura de democracia participativa construída em cima de diversos componentes Ruby on Rails. Além disso, utiliza o banco de dados PostgreSQL, Ruby e Node.js.

No que diz respeito à nuvem, visamos integrar o Decidim em um ambiente escalável. Para isso, consideramos ferramentas como Dragonfly, um banco de dados moderno que substitui o Redis, e o StackGres, uma solução PostgreSQL. O diferencial dessas tecnologias reside em seu caráter open-source e na disponibilidade de um operador Kubernetes integrado. 


Ql, mas o que diferencia essas tecnologias das demais no mercado é seu status opensource e sua característica de possuir um operador em kubernetes. 


# Estrutura da Documentação

Esta documentação está dividida em várias seções para facilitar a compreensão e a navegação. Cada seção aborda um passo específico no processo de implementação:

# 1.Configuração Inicial com k3s

* Guia passo a passo para instalar o k3s localmente.
* Instruções sobre como testar diferentes configurações para o ambiente local.

# 2.Dragonfly Operator com Helm Chart

* Detalhes sobre a instalação do Dragonfly Operator usando a Helm chart.
* Registro do progresso na Wiki relacionado ao Dragonfly Operator.

# 3.StackGres Operator com Helm Chart

* Passos para instalar o StackGres Operator com Helm.
* Configuração do values.yaml específico para o StackGres.

# 4.GitOps com FluxCD

* Configuração do FluxCD para automatizar o fluxo de trabalho GitOps.
* Integração do Decidim com o FluxCD.
* Verificação do GitOps em ação com alterações no repositório.

# Documentação do Progresso

Para manter o registro do progresso, cada seção será continuamente atualizada com informações relevantes, screenshots e códigos pertinentes. Sinta-se à vontade para explorar cada seção conforme avançamos no projeto.

Esperamos que esta documentação forneça uma referência clara e útil para a implementação do Decidim em seu ambiente Kubernetes. Boa leitura!