
# Teste simulador
Este é o resultado da simulação do nosso program.hex o qual demonstra a utilização de todas das operações (add, sub, and, or, load, store, move, branch, bneg, halt, nop)

# O programa utilizado no teste esta em [program.asm](https://github.com/rodrigo-calovi/ks_project/blob/master/TESTE_SIMULACAO/program.asm) . 

# Programa teste rodado no simulador:
![program.png](https://github.com/rodrigo-calovi/ks_project/blob/master/TESTE_SIMULACAO/program.png)

# Simulação:
![simlacao_rogram.png](https://github.com/rodrigo-calovi/ks_project/blob/master/TESTE_SIMULACAO/simulacao_program.png)


# Diagrama de estados
O programa inicializa no estado 'INICIO', após inicializar as variáveis necessárias ele passa para o estado 'DECODE'.

No estado 'DECODE' ele verifica se _decoded_instruction_ for:

--> igual a I_ADD ele vai para o estado `ADD`, operacao recebe "01" e vai para o estado 'ULA'.

--> igual a I_SUB ele vai para o estado `SUB`, operacao recebe "10" e vai para o estado 'ULA'.

--> igual a I_AND ele vai para o estado `E_AND`, operacao recebe "11" e vai para o estado 'ULA'.

--> igual a I_OR ele vai para o estado `E_OR`, operacao recebe "00" e vai para o estado 'ULA'.



--> igual a I_LOAD ele vai para o estado `LOAD`, inicializa as variáveis necessárias e vai para o estado 'PC'.

--> igual a I_STORE ele vai para o estado `STORE`, inicializa as variáveis necessárias e vai para o estado 'PC'.

--> igual a I_MOVE ele vai para o estado `MOVE`,  inicializa as variáveis necessárias e vai para o estado 'PC'.



--> igual a I_BRANCH ele vai para o estado `E_BRANCH`,  inicializa as variáveis necessárias e vai para o estado 'PC'.

--> igual a I_BZERO ele vai para o estado `BZERO`,  inicializa as variáveis necessárias e vai para o estado 'PC'.

--> igual a I_NBEG ele vai para o estado `BNEG`,  inicializa as variáveis necessárias e vai para o estado 'PC'.



--> igual a I_NOP ele vai para o estado `NOP`,  inicializa as variáveis necessárias e vai para o estado 'PC'.

--> igual a I_HALT ele vai para o estado `E_HALT` e finaliza o programa.



O estado 'ULA' inicializa as variáveis necessárias para a ULA funcionar e vai para o estado 'PC'.

O estado 'PC' inicializa as variáveis necessárias para que a contagem do program_counter funcione corretamente, após isso volta para o estado 'INICIO'.

A imagem abaixo está em [diagrama_estados.png](https://github.com/rodrigo-calovi/ks_project/blob/master/TESTE_SIMULACAO/diagrama_estados.png)
![diagramaestados.png](https://github.com/rodrigo-calovi/ks_project/blob/master/TESTE_SIMULACAO/diagrama_estados.png)






