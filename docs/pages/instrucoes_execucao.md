# Como executar o projeto localmente

Para atualizar o relatório no Excel, primeiro coloque o banco `AdventureWorks` em execução na máquina virtual. Comece com o terminal aberto na raiz do repositório (PowerShell no Windows, ou terminal bash/zsh no Linux ou macOS).

## 1. Preparar o ambiente

- Instale Vagrant e VirtualBox em um computador compatível com a imagem `amd64`. A VM usa 4 CPUs virtuais e 4 GB de memória.
- Deixe a porta TCP `14330` livre em `127.0.0.1`. O VirtualBox encaminha as conexões recebidas nessa porta para a porta `1433` da VM. O primeiro provisionamento precisa de acesso à internet para baixar a imagem e os pacotes.
- Para atualizar o arquivo, use o Excel para desktop no Windows com Power Query (ou uma máquina Windows/VM com acesso a `127.0.0.1:14330`). O Ansible e o SQL Server são instalados dentro da VM.

O [Vagrantfile](../../infra/Vagrantfile) usa a biblioteca Ruby `dotenv` para ler a senha. Execute `vagrant plugin list` e, se `dotenv` estiver ausente, instale-a com `vagrant plugin install dotenv`.

Crie o arquivo de configuração a partir do [modelo de variáveis](../../.env.example) e abra-o no editor.

**Windows (PowerShell):**

```powershell
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
notepad .env
```

**Linux / macOS:**

```bash
[ -f .env ] || cp .env.example .env
${EDITOR:-nano} .env
```

No arquivo `.env`, defina `DATABASE_PASSWORD` com uma senha de sua escolha para o usuário `sa`. Use ao menos oito caracteres e combine letras maiúsculas, letras minúsculas, números e símbolos. O provisionamento define essa senha na criação da instância. Em uma VM já configurada, use a senha vigente.

## 2. Subir a VM e preparar o banco

**Windows (PowerShell):**

```powershell
Set-Location infra
vagrant up --provider=virtualbox
```

**Linux / macOS:**

```bash
cd infra
vagrant up --provider=virtualbox
```

Na primeira inicialização, o [playbook do Ansible](../../infra/ansible/playbook.yml) instala o SQL Server 2025 Developer, restaura o [backup AdventureWorks2025.bak](../../database/data/AdventureWorks2025.bak) com o nome `AdventureWorks` e verifica se o banco está `ONLINE`. Em seguida, cria o esquema `analytics` e as views `analytics.calendar` e `analytics.operation`. Aguarde o fim do provisionamento com `failed=0` no resumo do Ansible.

## 3. Conferir a origem do relatório

No diretório `infra`, entre na VM com `vagrant ssh`. No terminal Linux que se abrir, execute a consulta abaixo e informe a senha de `sa` quando solicitada.

```bash
/opt/mssql-tools18/bin/sqlcmd -S localhost,1433 -U sa -C -b -d AdventureWorks -Q "SELECT TOP (5) ano, mes, produto, faturamento FROM analytics.operation ORDER BY ano, mes, produto;"
```

O resultado deve exibir cinco linhas da view de vendas. Digite `exit` para voltar ao terminal do hospedeiro. Para conferir também o encaminhamento da porta usado pelo Excel, execute o comando correspondente no computador hospedeiro:

**Windows (PowerShell):**

```powershell
Test-NetConnection 127.0.0.1 -Port 14330
```

Procure por `TcpTestSucceeded : True`.

**Linux / macOS:**

```bash
nc -zv 127.0.0.1 14330
```

(Se `nc` não estiver disponível, você também pode usar `bash -c 'cat < /dev/null > /dev/tcp/127.0.0.1/14330' && echo "OK"`.)

## 4. Atualizar o relatório no Excel

1. Com a VM em execução, abra a [planilha Relatório Operacional](../../report/Relatório_Operacional.xlsx) no Excel.
2. Na guia **Dados**, selecione **Atualizar Tudo**. Em **Consultas e Conexões**, acompanhe a consulta **View Analítica da Operação**.
3. A consulta já aponta para o servidor `127.0.0.1:14330` e para o banco `AdventureWorks`. Quando o Excel pedir credenciais, selecione **Banco de Dados**. Informe o usuário `sa` e a senha definida em `DATABASE_PASSWORD`. Clique em **Conectar**.
4. Aguarde a conclusão da atualização e abra a aba **DASHBOARD**. Se o Excel reutilizar credenciais incorretas, abra **Dados → Obter Dados → Configurações da Fonte de Dados**, edite as permissões dessa origem e tente a atualização novamente.

![Janela do Excel para autenticação no SQL Server local, com a opção Banco de Dados selecionada e o usuário sa](../assets/update_connection.png)

## Encerrar e retomar

A partir de `infra` (no PowerShell no Windows ou no terminal no Linux/macOS), use `vagrant halt` para desligar a VM preservando o banco. Na próxima sessão, execute `vagrant up`. Se precisar reaplicar os scripts SQL ou retomar um provisionamento interrompido com a VM ligada, use `vagrant provision`. O playbook restaura o backup somente quando o banco ainda não existe.

[Voltar à apresentação do projeto](../../README.md) · [Explorar o dashboard e as visualizações](dashboard.md)