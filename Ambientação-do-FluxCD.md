## Primeiro Passo: Criação do Cluster com Kind

### Pré-requisitos

Antes de começar, certifique-se de que você tenha:

- **Docker** instalado em sua máquina. O Docker é necessário para executar o Kind, que é uma ferramenta para executar clusters Kubernetes localmente.
- **Kind** instalado. Kind é uma ferramenta que permite criar clusters Kubernetes em sua máquina local usando Docker. Você pode instalar o Kind seguindo as instruções na [página oficial do Kind](https://kind.sigs.k8s.io/docs/user/quick-start/#installation).
- **Chocolatey** instalado. Chocolatey é um gerenciador de pacotes para Windows que permite instalar o FluxCD facilmente. Você pode instalar o Chocolatey seguindo as instruções na [página oficial do Chocolatey](https://chocolatey.org/install).

### Passo 1: Criar um Cluster Kubernetes com Kind

1. **Criar um Cluster Kubernetes**: Use o comando `kind create cluster` para criar um novo cluster Kubernetes local. Este comando cria um cluster com o nome padrão "kind".

   ```bash
   kind create cluster
   ```

2. **Verificar o Cluster**: Após a criação do cluster, você pode verificar se ele está funcionando corretamente com o comando `kubectl get nodes`.

   ```bash
   kubectl get nodes
   ```

   Este comando deve listar o nó do seu cluster recém-criado.

### Passo 2: Clonar o Repositório do FluxCD

Antes de configurar o FluxCD, é importante clonar o repositório do FluxCD que contém o template padrão para a máquina local.

1. **Clonar o Repositório**: Clone o repositório do FluxCD que contém o template padrão para a máquina local. Este repositório geralmente contém os manifestos do Kubernetes que o FluxCD irá gerenciar.

   ```bash
   git clone https://github.com/andreswebs/decidim-k8s.git
   ```

### Passo 3: Gerar uma Chave de Implantação

Antes de configurar o FluxCD, é importante gerar uma chave de implantação para autenticar o acesso ao seu repositório Git.

1. **Gerar a Chave de Implantação**: Execute os seguintes comandos para gerar uma chave de implantação. Este exemplo assume que as chaves serão salvas em `./keys/kind-local`.

   ```bash
   export KEY_DIR="$(pwd)/keys/kind-local"
   mkdir -p "${KEY_DIR}"
   ssh-keygen -t ed25519 -f "${KEY_DIR}/identity" -q -N "" -C "" < /dev/null
   ```

2. **Obter o Conteúdo da Chave Pública**: Para obter o conteúdo da chave pública gerada, execute o comando:

   ```bash
   cat "${KEY_DIR}/identity.pub"
   ```

   Copie o conteúdo da chave pública, pois você precisará adicioná-la ao seu repositório Git para permitir que o FluxCD acesse e gerencie os manifestos do Kubernetes.

### Passo 4: Instalar o FluxCD com Chocolatey

#### 1. Instalar o FluxCD

Para instalar o FluxCD usando o Chocolatey, execute o seguinte comando no PowerShell ou no prompt de comando como administrador:

```powershell
choco install flux-cli
```

Este comando instala a CLI do FluxCD em sua máquina.

#### 2. Verificar a Instalação

Após a instalação, você pode verificar se o FluxCD está funcionando corretamente com o seguinte comando:

```bash
flux check
```

Este comando verifica se o FluxCD está instalado corretamente e se pode se comunicar com o cluster Kubernetes.

### Passo 5: Configurar o FluxCD

Para configurar o FluxCD, você precisa criar um repositório Git que conterá os manifestos do Kubernetes que o FluxCD irá gerenciar. Este repositório pode ser privado ou público, dependendo de suas necessidades.

1. **Criar um Repositório Git**: Se você ainda não criou um repositório Git, crie um novo repositório Git em sua plataforma de escolha (GitHub, GitLab, Bitbucket, etc.).

2. **Inicializar o Repositório com Manifestos de Exemplo**: Clone o repositório e inicialize-o com alguns manifestos de exemplo para começar.

3. **Configurar o FluxCD para Usar o Repositório**: Use o comando `flux bootstrap` para configurar o FluxCD para usar o repositório Git que você acabou de criar.

   ```bash
   flux bootstrap git \
   --url=git@github.com:your-username/your-repo.git \
   --branch=main \
   --path=./clusters/my-cluster
   ```

   Substitua `git@github.com:your-username/your-repo.git` pelo URL do seu repositório Git e `./clusters/my-cluster` pelo caminho dentro do repositório onde você deseja que o FluxCD armazene os manifestos do cluster.

### Passo 6: Verificar a Configuração

Após a configuração, você pode verificar se o FluxCD está gerenciando corretamente os manifestos do seu cluster com o comando:

```bash
flux get kustomizations
```

Este comando lista todas as kustomizações (configurações de gerenciamento de manifestos) que o FluxCD está gerenciando.

## Conclusão

Agora você tem o FluxCD configurado e pronto para usar em seu ambiente Kubernetes local criado com o Kind. Com o FluxCD, você pode automatizar o processo de implantação, atualização e configuração de aplicativos, facilitando a entrega contínua e a integração contínua.

Para mais informações e detalhes sobre como usar o FluxCD, consulte a [documentação oficial do FluxCD](https://fluxcd.io/docs/).