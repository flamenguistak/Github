comandos git e github

git init para criar um novo repositório git

git add . para adicionar todos os arquivos do projeto para serem salvos (stage)

git commit -m "texto" para salvar a versão atual com uma mensagem

git branch -M main para renomear a branch principal de master para main

git remote add origin link_do_projeto para adicionar um repositório remoto

git push -u origin main para enviar o projeto para o repositório remoto

git pull origin main para pegar as alterações do repositório remoto para uso local

git clone link_do_repositorio para criar uma cópia do repositório na máquina

git checkout -b nome-da-sua-branch para criar uma nova branch

git branch lista todas as branchs

git checkout nome-da-branch para trocar de branch

git branch -d nome-da-sua-branch para apagar a branch

git merge nova_branch para mesclar o conteúdo de um repositório para outro ( você precisa estar no repositório de destino e no comando colocar o de origem)

git config user.email "email" para criar e-mail para um projeto --global para configurar como padrão para todos os projetos
git config user.name "Nome " para criar o nome de um projeto --global para configurar como padrão para todos os projetos

git remote add origin git@github-pessoal:seu-usuario/novo-projeto.git para adicionar um repositório via SSH

git remote set-url origin O_LINK_COPIADO_DO_SITE para alterar repositorio para uso ssh