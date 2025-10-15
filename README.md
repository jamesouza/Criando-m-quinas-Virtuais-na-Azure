# 🚀 Laboratório: Provisionando uma Máquina Virtual Windows Server no Azure

Este guia documenta o processo padronizado para criar e configurar uma **Máquina Virtual (VM) com Windows Server 2022** utilizando o Portal do Azure. O objetivo é criar um ambiente de testes isolado, ideal para validar aplicações, estudar infraestrutura como serviço (IaaS) ou simular um ambiente de servidor.

---

## 🎯 Objetivos de Aprendizagem

Ao final deste guia, você será capaz de:
- Provisionar um recurso de computação (VM) no Azure.
- Configurar regras de rede básicas (NSG) para permitir acesso RDP e HTTP.
- Conectar-se a uma VM Windows remotamente.
- Instalar uma role de servidor (IIS) via PowerShell para validar a conectividade.

---

## 📋 Pré-requisitos

- Uma **conta Microsoft com uma assinatura do Azure ativa**.
- Se não possuir uma, você pode criar uma conta gratuita [aqui](https://azure.microsoft.com/free).

> ⚠️ **Nota:** Este guia destina-se a fins educacionais. Configurações de produção exigem considerações adicionais de segurança, rede e resiliência.

---

## 🔧 Guia Passo a Passo

### Etapa 1: Acessar o Portal Azure 🔑

1.  Navegue até o [Portal do Azure](https://portal.azure.com).
2.  Faça login com as credenciais da sua conta Microsoft.

### Etapa 2: Configurar e Criar a Máquina Virtual 🖥️

1.  Na barra de pesquisa principal, digite `Máquinas virtuais` e selecione o serviço correspondente.
2.  Clique em **+ Criar** e selecione **Máquina virtual do Azure**.
3.  Preencha a aba **Básicos** com as seguintes informações:

#### Detalhes da Instância
| Campo | Valor Recomendado | Descrição |
| :--- | :--- | :--- |
| **Nome da VM** | `LabWinVM` | Nome único e descritivo para a máquina virtual. |
| **Imagem** | `Windows Server 2022 Datacenter: Azure Edition - x64 Gen2` | Sistema operacional base para a VM. |
| **Região** | `(Leste dos EUA)` ou a mais próxima de você | Localização geográfica do datacenter onde a VM será hospedada. |
| **Tamanho** | `Standard_B2s` (ou similar) | Define a capacidade de CPU e RAM. B-series é ideal para testes. |

#### Conta de Administrador
| Campo | Valor Recomendado | Descrição |
| :--- | :--- | :--- |
| **Nome de usuário**| `azureadmin` | Usuário local para administrar a VM. |
| **Senha** | *Sua senha forte* | Deve ter no mínimo 12 caracteres e atender aos requisitos de complexidade. |

#### Regras de Porta de Entrada (Firewall)
| Campo | Valor Recomendado | Descrição |
| :--- | :--- | :--- |
| **Portas de entrada públicas** | `Permitir portas selecionadas` | Habilita o acesso externo à VM. |
| **Selecionar portas** | `RDP (3389)` e `HTTP (80)` | RDP para conexão remota e HTTP para testar o servidor web. |

4.  Clique no botão **Examinar + criar**.
5.  Após a validação ser bem-sucedida, revise as configurações e clique em **Criar**.

---

### Etapa 3: Conectar-se à VM via RDP 🔗

Aguarde a conclusão do provisionamento.

1.  Na página de implantação, clique em **Ir para o recurso**.
2.  No painel da VM, selecione **Conectar** e depois **RDP**.
3.  Mantenha as configurações padrão e clique em **Baixar Arquivo RDP**.
4.  Abra o arquivo `.rdp` baixado.
5.  Na janela de Conexão de Área de Trabalho Remota, insira o nome de usuário (`azureadmin`) e a senha que você definiu na Etapa 2.

---

### Etapa 4: Instalar o Servidor Web (IIS) e Validar o Acesso 🌐

Para confirmar que a regra da porta HTTP (80) está funcionando, vamos instalar o servidor web IIS.

1.  Dentro da VM, abra o **PowerShell como Administrador**.
2.  Execute o seguinte comando para instalar o IIS:

    ```powershell
    Install-WindowsFeature -name Web-Server -IncludeManagementTools
    ```
3.  Após a instalação, abra um navegador **no seu computador local** (fora da VM).
4.  Navegue até o **Endereço IP Público** da sua VM (você pode encontrá-lo na página de Visão Geral da VM no Portal do Azure).

    Você deverá ver a página de boas-vindas padrão do IIS. Isso confirma que sua VM está online e acessível pela internet.

---

### Etapa 5: Limpeza de Recursos 🧹

> **Importante:** Para evitar custos inesperados, sempre exclua os recursos que não estiver mais utilizando.

1.  No Portal do Azure, navegue até **Grupos de Recursos**.
2.  Selecione o grupo de recursos que você usou para este laboratório (ex: `MyResourceGroup`).
3.  Clique em **Excluir grupo de recursos**, digite o nome do grupo para confirmar e clique em **Excluir**.

---

## ✅ Conclusão

Com sucesso, você provisionou, configurou e acessou uma Máquina Virtual Windows no Azure. Este processo é a base para hospedar aplicações, configurar ambientes de desenvolvimento ou gerenciar qualquer carga de trabalho que exija um sistema operacional Windows na nuvem.
