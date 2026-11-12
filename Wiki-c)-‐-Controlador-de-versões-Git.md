
# Git - Instalação e Configuração

## 1. Introdução

O Git é um sistema de controlo de versões que permite acompanhar as alterações feitas nos ficheiros de um projeto.

É utilizado para guardar versões do trabalho, recuperar alterações anteriores e facilitar o trabalho em equipa.

## 2. Vantagens do Git

- Permite guardar o histórico de alterações.
- Facilita o trabalho em equipa.
- Permite recuperar versões anteriores.
- Ajuda a organizar projetos.
- Permite trabalhar em diferentes versões através de branches.

## 3. Instalação do Git

### Windows

1. Aceder ao site https://git-scm.com/
2. Clicar em Download.
3. Escolher a versão para Windows.
4. Executar o instalador.
5. Seguir os passos da instalação.
6. Abrir o Git Bash.

### Linux (Ubuntu)

Abrir o terminal e executar:

Atualizar os pacotes:

```bash
sudo apt update
```

Instalar o Git:

```bash
sudo apt install git
```

Verificar a instalação:

```bash
git --version
```

## 4. Configuração Básica

Depois de instalar o Git, é necessário configurar o nome e o email do utilizador.

Definir o nome:

```bash
git config --global user.name "O Teu Nome"
```

Definir o email:

```bash
git config --global user.email "email@exemplo.com"
```

Consultar as configurações:

```bash
git config --list
```

## 5. Criação de Repositórios

Um repositório é uma pasta onde o Git guarda os ficheiros e o histórico das alterações de um projeto.

Para criar uma pasta:

```bash
mkdir MeuProjeto
```

Entrar na pasta:

```bash
cd MeuProjeto
```

Inicializar o repositório:

```bash
git init
```

## 6. Adicionar Ficheiros

Para verificar os ficheiros alterados:

```bash
git status
```

Adicionar um ficheiro:

```bash
git add ficheiro.txt
```

Adicionar todos os ficheiros:

```bash
git add .
```

## 7. Criar Commits

Um commit é um registo das alterações realizadas no projeto.

Para criar um commit:

```bash
git commit -m "Primeiro commit"
```

Consultar o histórico:

```bash
git log
```

## 8. Criar Branches

Uma branch permite trabalhar numa versão diferente do projeto sem alterar diretamente a versão principal.

Criar uma branch:

```bash
git branch nova-funcionalidade
```

Mudar para essa branch:

```bash
git switch nova-funcionalidade
```

Criar e mudar de branch ao mesmo tempo:

```bash
git switch -c nova-funcionalidade
```

Consultar as branches:

```bash
git branch
```

## 9. Merges

Um merge permite juntar as alterações de uma branch noutra.

Primeiro, mudar para a branch principal:

```bash
git switch main
```

Depois, juntar as alterações:

```bash
git merge nova-funcionalidade
```

Desta forma, as alterações da branch nova-funcionalidade são integradas na branch main.

## 10. Ligar o Git ao GitHub

Para ligar um repositório local ao GitHub, primeiro é necessário criar um repositório no site.

Depois, executar:

```bash
git remote add origin https://github.com/utilizador/repositorio.git
```

Enviar os ficheiros para o GitHub:

```bash
git push -u origin main
```

## 11. Atualizar o Repositório

Para obter as alterações mais recentes do repositório remoto:

```bash
git pull
```

Para enviar alterações locais:

```bash
git push
```

## 12. Clonar Repositórios

Para copiar um repositório existente do GitHub:

```bash
git clone https://github.com/utilizador/repositorio.git
```

Este comando cria uma cópia local do projeto.

## 13. Resolver Conflitos

Um conflito acontece quando existem alterações incompatíveis nos mesmos ficheiros.

Para resolver um conflito:

1. Executar o merge.
2. Identificar os ficheiros com conflitos.
3. Abrir os ficheiros e analisar as alterações.
4. Escolher as alterações que devem permanecer.
5. Guardar os ficheiros.
6. Adicionar os ficheiros corrigidos:

```bash
git add .
```

7. Criar um commit:

```bash
git commit -m "Resolver conflitos"
```

## 14. Comandos Git Mais Utilizados

| Comando | Função |
|---|---|
| git init | Criar um repositório |
| git clone | Clonar um repositório |
| git status | Verificar alterações |
| git add . | Adicionar ficheiros |
| git commit -m | Guardar alterações |
| git log | Consultar histórico |
| git branch | Consultar branches |
| git switch | Mudar de branch |
| git merge | Juntar branches |
| git push | Enviar alterações |
| git pull | Receber alterações |

## 15. Conclusão

O Git é uma ferramenta importante para controlar as versões de um projeto.

Permite guardar alterações, criar branches, juntar versões e trabalhar em equipa através do GitHub.

Com este manual é possível aprender as operações básicas necessárias para utilizar o Git.

## 16. Referências

- Site oficial: https://git-scm.com/
- Documentação: https://git-scm.com/doc
- GitHub: https://github.com/
- GitHub Docs: https://docs.github.com/