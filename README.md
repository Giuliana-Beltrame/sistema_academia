# sistema_academia
Este é um sistema simples em Python para controlar a entrada de alunos em uma academia.   O usuário pode cadastrar alunos, listar quem está cadastrado, registrar entrada e remover alunos.

import os

alunos = []

def limpar_tela():
    os.system('cls' if os.name == 'nt' else 'clear')

def exibir_titulo():
    print(' Sistema de Controle de Entrada na Academia \n')

def cadastrar_aluno():
    limpar_tela()
    exibir_titulo()
    nome = input('Digite o nome do aluno: ')
    plano = input('Digite o plano (Mensal/Trimestral/Anual): ')
   
    for aluno in alunos:
        if aluno['nome'].lower() == nome.lower():
            print(f' O aluno {nome} já está cadastrado!\n')
            return
    
    alunos.append({'nome': nome, 'plano': plano, 'presente': False})
    print(f' Aluno {nome} cadastrado com sucesso!\n')

def listar_alunos():
    limpar_tela()
    exibir_titulo()
    if not alunos:
        print('Nenhum aluno cadastrado.\n')
    else:
        print(f"{'Nome'.ljust(20)} | {'Plano'.ljust(12)} | Status")
        print('-'*45)
        for aluno in alunos:
            status = ' Na academia' if aluno['presente'] else ' Ausente'
            print(f"{aluno['nome'].ljust(20)} | {aluno['plano'].ljust(12)} | {status}")
        print()


def registrar_entrada():
    limpar_tela()
    exibir_titulo()
    nome = input('Digite o nome do aluno: ')
    for aluno in alunos:
        if aluno['nome'].lower() == nome.lower():
            aluno['presente'] = True
            print(f'Entrada registrada para {aluno["nome"]}!\n')
            return
    print(' Aluno não encontrado.\n')


def remover_aluno():
    limpar_tela()
    exibir_titulo()
    nome = input('Digite o nome do aluno que deseja remover: ')
    for aluno in alunos:
        if aluno['nome'].lower() == nome.lower():
            confirmar = input(f'Tem certeza que deseja remover {aluno["nome"]}? (s/n): ')
            if confirmar.lower() == 's':
                alunos.remove(aluno)
                print(f' Aluno {aluno["nome"]} removido com sucesso!\n')
            else:
                print('Remoção cancelada.\n')
            return
    print(' Aluno não encontrado.\n')


def menu():
    while True:
        limpar_tela()
        exibir_titulo()
        print('1. Cadastrar aluno')
        print('2. Listar alunos')
        print('3. Registrar entrada')
        print('4. Remover aluno')
        print('5. Sair\n')
        
        opcao = input('Escolha uma opção: ')
        
        if opcao == '1':
            cadastrar_aluno()
        elif opcao == '2':
            listar_alunos()
            input('Pressione Enter para voltar ao menu...')
        elif opcao == '3':
            registrar_entrada()
            input('Pressione Enter para voltar ao menu...')
        elif opcao == '4':
            remover_aluno()
            input('Pressione Enter para voltar ao menu...')
        elif opcao == '5':
            print('Saindo do sistema...')
            break
        else:
            print(' Opção inválida! Tente novamente.')
            input('Pressione Enter para voltar ao menu...')

if __name__ == '__main__':
    menu()
****
