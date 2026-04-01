# Aula 01 - Ferramentas Básicas EDA

Repositório referente à prática da Aula 01 da residência CI Expert.

## Conteúdos praticados

- Linux básico
- Git
- Shell Script
- SystemVerilog
- Tcl

## Estrutura do repositório

- `gen-prj.sh`: script para criação automática de projetos
- `hello.tcl`: exemplo em Tcl trabalhado em aula
- `scripts/hello.sh`: script simples de teste
- `prj/hello/rtl/dut.sv`: RTL do projeto hello
- `prj/hello/tb/tb_top.sv`: testbench do projeto hello
- `prj/hello/docs/README.md`: arquivo gerado pela estrutura do projeto

## O que foi feito

- inicialização de repositório Git
- criação de branch para desenvolvimento do shell script
- implementação do `gen-prj.sh`
- criação do projeto `hello`
- implementação do RTL e testbench do projeto `hello`
- criação e execução do exemplo `hello.tcl`

## Uso do script

Sem argumento:

`./gen-prj.sh`

Com argumento:

`./gen-prj.sh hello`

## Projeto hello

O projeto `hello` contém:

- DUT de uma porta AND
- testbench com estímulos de entrada

## Simulação

O fluxo da aula utiliza:

`vcs -sverilog ../rtl/dut.sv tb_top.sv`
`./simv`

No ambiente local, a simulação não foi executada por indisponibilidade da ferramenta `vcs`.

## Observação

A branch `calc` foi iniciada com o DUT `calc4.sv`, mas essa parte ficou parcial.
