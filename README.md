# Edge Window Loop

## Descrição

Este projeto contém o script `tab_open.py`, que executa repetidamente o comando do Microsoft Edge para abrir uma nova janela do navegador no Windows.

O script usa `subprocess.Popen()` dentro de um loop infinito (`while True`) e chama:

```bat
cmd /c start "" msedge --new-window
```

Assim, uma nova instância do Microsoft Edge é iniciada continuamente enquanto o processo Python estiver ativo.

## Requisitos

- Windows
- Python 3
- Microsoft Edge instalado e disponível pelo comando `msedge`

## Como executar

No terminal, dentro da pasta do projeto, execute:

```powershell
python tab_open.py
```

## Como parar

Pressione `Ctrl+C` no terminal onde o script está sendo executado.

Se várias janelas já tiverem sido abertas, feche-as manualmente ou finalize os processos do Edge pelo Gerenciador de Tarefas.

## Aviso

O script possui um loop infinito e pode abrir muitas janelas rapidamente, consumindo memória e recursos do computador. Use-o com cuidado e apenas para testes controlados.
