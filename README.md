# ZIGSH

Um shell minimalista desenvolvido em Zig para Linux, como parte de um trabalho prático acadêmico.

O `zigsh` lê comandos linha a linha, executa programas externos e oferece um pequeno conjunto de comandos internos, com suporte a redirecionamentos, pipelines e execução em segundo plano.

## Requisitos

- Linux
- [Zig](https://ziglang.org/download/) **0.16.0** ou superior (veja `minimum_zig_version` em `build.zig.zon`)
- `bash` e utilitários básicos (`cat`, `grep`, `wc`, `yes`, `head`, `sleep`, `ls`) para os testes de integração

## Compilação e execução

```bash
# Compila o projeto (binário em zig-out/bin/zigsh)
zig build

# Compila e executa o shell
zig build run

# Executa os testes unitários e de integração
zig build test
```

## Uso

O prompt exibe o diretório atual:

```
zigsh [/home/usuario]> 
```

Para encerrar, use `exit` ou `Ctrl+D` (fim da entrada).

### Comandos internos

| Comando          | Descrição                                                         |
|------------------|-------------------------------------------------------------------|
| `cd <diretorio>` | Altera o diretório atual.                                         |
| `pwd`            | Exibe o diretório atual.                                          |
| `help`           | Exibe a lista de comandos internos.                               |
| `exit [codigo]`  | Encerra o shell, opcionalmente com um código de saída (0 a 255).  |

### Comandos externos

Qualquer outro comando é executado como um processo filho:

```
zigsh [/tmp]> /bin/echo ola
ola
```

### Redirecionamentos

| Operador    | Efeito                                      |
|-------------|---------------------------------------------|
| `> arq`     | Redireciona a saída padrão para `arq`       |
| `< arq`     | Lê a entrada padrão de `arq`                |
| `2> arq`    | Redireciona a saída de erro para `arq`      |

```
zigsh [/tmp]> /bin/echo conteudo > saida.txt
zigsh [/tmp]> /bin/cat < saida.txt
conteudo
zigsh [/tmp]> /bin/ls /nao-existe 2> erros.txt
```

### Pipelines

Use `|` para ligar a saída de um comando à entrada do próximo. Redirecionamentos funcionam nas pontas: `<` no primeiro comando e `>` no último.

```
zigsh [/tmp]> /bin/cat entrada.txt | /bin/grep termo
zigsh [/tmp]> /bin/cat < entrada.txt | /bin/grep termo | /usr/bin/wc -l > contagem.txt
```

### Execução em segundo plano

Termine a linha com `&` para que o shell não aguarde o término do processo (ou de toda a pipeline):

```
zigsh [/tmp]> /bin/sleep 5 &
[Processo disparado em segundo plano]
```

## Estrutura do projeto

```
.
├── build.zig            # Script de build (executável, testes unitários e de integração)
├── build.zig.zon        # Metadados do pacote
├── src/
│   ├── main.zig         # Laço principal: prompt, leitura e despacho dos comandos
│   ├── parser.zig       # Tokenização, redirecionamentos, pipes e background
│   ├── builtins.zig     # Comandos internos (cd, pwd, help, exit)
│   └── executor.zig     # Execução de comandos externos e pipelines
└── tests/
    └── integracao.sh    # Testes de integração, executados por `zig build test`
```

## Testes

`zig build test` executa dois conjuntos de testes:

- **Unitários**: blocos `test` nos módulos `parser`, `builtins` e `executor`.
- **Integração**: o script `tests/integracao.sh` inicia o `zigsh` compilado em um diretório temporário e verifica prompt, comandos internos, redirecionamentos, pipelines (inclusive com 1 MiB de dados e consumidor que encerra antes, como `yes | head -n 1`), execução em segundo plano e códigos de saída.

## Decisões de implementação

- Em uma pipeline, o shell fecha sua cópia da ponta de leitura de cada pipe logo após criar o consumidor. Assim, se o consumidor terminar antes, o produtor recebe `SIGPIPE` em vez de bloquear.
- Em `cmd1 | cmd2 &`, o `&` do último comando é propagado para toda a pipeline.
- Comandos internos só são reconhecidos quando a linha contém um único comando (sem pipe).

## Limitações conhecidas

- A linha é dividida apenas por espaços e tabulações: não há suporte a aspas, escapes ou expansão de variáveis e curingas.
- Os operadores `>`, `<`, `2>` e `&` precisam estar separados por espaços.
- Não há redirecionamento com acréscimo (`>>`).
- Um `|` sempre separa comandos, mesmo que apareça em um argumento.
- Processos em segundo plano não são acompanhados (sem controle de jobs).
- Os comandos internos não aceitam redirecionamentos.
- Os exemplos e testes usam caminhos absolutos (`/bin/echo`, etc.).

## Integrantes
- Cauã Mendes
- Emanuelly Gomes Rocha Dantas
- Gabriel Frasão
- Stephany de França Inacio Dutra

