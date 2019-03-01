# Abrindo o Projeto
Neste tópico iremos abordar os primeiros passos ao abrir o projeto, explicar algumas características relacionadas a organização das pastas, códigos assim como também ações que você deve tomar para garantir que tudo vai está funcionando corretamente.

Você pode começar fazendo o 🔗[download do projeto através deste link](https://github.com/guilhermelim/Process-Memory-Tools/archive/master.zip) ou diretamente na pagina principal pressionando o botão `Clone or download > Download ZIP`
![Fazendo o Download do Projeto](https://github.com/guilhermelim/Process-Memory-Tools/blob/master/WIKI/Download_Projeto.gif?raw=true)
<br />

Após ter efetuado o download utilize um descompactador de arquivos de sua preferencia para extrair os arquivos compactado no formato ZIP.
![Descompactar o Arquivo ZIP](https://github.com/guilhermelim/Process-Memory-Tools/blob/master/WIKI/Descompactar_Projeto.gif?raw=true)
> Recomendo a utilização do 🔗[Bandizip](https://www.bandisoft.com/bandizip), que embora não seja tão popular como o seu concorrente mais forte 🔗[WinRAR](https://www.win-rar.com/download.html), oferece melhor desempenho e uma quantidade superior de suporte a variedades de tipos de arquivos diferentes.
<br />

Com o projeto aberto, para garantir que tudo vai funcionar corretamente é importante certificasse que nas propriedades de configuração geral em padrões do projeto, você esteja utilizando Conjunto de Caracteres Multibyte. Com o botão direito do mouse no projeto navegue até: `Process Memory Tools > 🔧 Propriedades > Propriedades de Configuração > Geral > Padrões do Projeto > Conjunto de Caracteres: Usar Conjunto de Caracteres Multibyte`
![Usar Conjunto de Caracteres Multibyte](https://github.com/guilhermelim/Process-Memory-Tools/blob/master/WIKI/Conjunto_de_Caracteres.gif?raw=true)
<br />

# Estrutura de Pastas do Projeto
<h3 align="lest">
  <img src="https://github.com/guilhermelim/Process-Memory-Tools/blob/master/WIKI/Estrutura_do_Projeto.png?raw=true" alt="Estrutura de Pastas do Projeto" width="157" height="235.5" />
</h3>

No Projeto há apenas trés arquivos relevantes que você certamente irá abrir, ler, alterar e utilizar são eles: `Main.cpp`, `UI.h`, `MemoryTools.h`.
<br />
# Uma breve apresentação do arquivo `Main.cpp`<br />

```cpp
//  INCLUDES
#include "pch.h"
#include "UI.h"
#include "MemoryTools.h"
                                                                                                                                                                                                                                 
//  Program Settings
using namespace std;
DWORD PROCESS_ID;  // Está variável é responsável por armazenar o ID do Processo que você deseja acessar.

//  Main
int main()
{
	// Apresenta uma UI de Welcome na inicialização
	SetTitle_lithe(); // Você pode alterar o modelo de acordo com sua preferencia no header UI.h
	
	// Declarando o Process Memory Tools
	const char PROCESS_NAME[] = "Game.exe";  // Digite o nome do seu processo.
	PROCESS_ID = GetProcessID(PROCESS_NAME); // Pega o PID do processo especificado.

	if (PROCESS_ID == 0) {  // Verifica se o processo existe.
		printf(" O processo '%s' não está em execução, abra e tente novamente!", PROCESS_NAME);
		getchar();
		return 0;  // Fecha o programa caso o processo não sejá encontrado.
	}

	printf("Processo encontrado!\nNome: %s\t\tPID: %d\n", PROCESS_NAME, PROCESS_ID);
	
	getchar();  // Espera até que alguma tecla sejá precionada.
}

```

Iremos realizar uma breve analise de todo o código para esclarecimento.

* **Includes**
  * `#include "pch.h"` ->  Este cabeçalho é responsável por incluir cabeçalhos padrões no _Main.cpp_. Isso evita um código surjo. Você pode obter mais detalhes a respeito no tópico [Arquivos de Cabeçalho](https://github.com/guilhermelim/Process-Memory-Tools).
  * `#include "UI.h"` ->  Este cabeçalho é responsável por criar e apresentar telas de boas vindas. Você pode obter mais detalhes a respeito no tópico [Arquivos de Cabeçalho](https://github.com/guilhermelim/Process-Memory-Tools).
  * `#include "MemoryTools.h"` ->  Este cabeçalho é responsável por todas as funções de leitura e manipulação da memoria da qual esta documentação é dedicada.

* **Variáveis de Configuração do Programa**
  * `DWORD PROCESS_ID;` ->  Está variável é responsável por armazenar o ID do Processo que você deseja acessar. Você pode visualizar o _PID_ de um processo no `Gerenciador de Tarefas > Detalhes`.
![Gerenciador_de_Tarefas_PID](https://github.com/guilhermelim/Process-Memory-Tools/blob/master/WIKI/Gerenciador_de_Tarefas_PID.png?raw=true)

* **Função main()**
  * `SetTitle_lithe();` ->  Apresenta uma UI de Welcome na inicialização.
  * `const char PROCESS_NAME[] = "Game.exe";` ->  Determina o processo alvo que você irá hackear.
  * `PROCESS_ID = GetProcessID(PROCESS_NAME);` ->  Pega o PID do processo especificado através do seu nome.
  * `if (PROCESS_ID == 0) {};` ->  Se a variável _PROCESS_NAME_ retornar 0 significa que não foi possível encontrar o processo. Caso a condição seja verdadeira ele apresenta uma mensagem de informando que o processo está fechado e em seguida fecha o programa.
  * `printf("Processo encontrado!\nNome: %s\t\tPID: %d\n", PROCESS_NAME, PROCESS_ID);` ->  Escreve no console o nome e PID do processo encontrado.
  * `getchar();` ->  Espera até que alguma tecla seja pressionada e depois o programa fecha.

> Na maior parte do tempo será principalmente este o arquivo que você irá utilizar para desenvolver o seu cheat.

# Uma breve apresentação do arquivo `UI.h`<br />
![UI Welcome](https://github.com/guilhermelim/Process-Memory-Tools/blob/master/WIKI/Welcome.gif?raw=true)
> Demostração do UI.h sendo utilizado na inicialização do programa.

```cpp
#pragma once
#include <Windows.h>
#include <iostream>

void SetTitle_lithe() {
	SetConsoleTitle("Process Memory Tools C++ - Family { CODE BUILDING }");
	system("color 0A");

	printf("\n");
	printf("       ██████╗ ██████╗ ██████╗ ███████╗    ██████╗ ██╗   ██╗██╗██╗     ██████╗ ██╗███╗   ██╗ ██████╗ \n");
	printf("      ██╔════╝██╔═══██╗██╔══██╗██╔════╝    ██╔══██╗██║   ██║██║██║     ██╔══██╗██║████╗  ██║██╔════╝ \n");
	printf("      ██║     ██║   ██║██║  ██║█████╗      ██████╔╝██║   ██║██║██║     ██║  ██║██║██╔██╗ ██║██║  ███╗\n");
	printf("      ██║     ██║   ██║██║  ██║██╔══╝      ██╔══██╗██║   ██║██║██║     ██║  ██║██║██║╚██╗██║██║   ██║\n");
	printf("      ╚██████╗╚██████╔╝██████╔╝███████╗    ██████╔╝╚██████╔╝██║███████╗██████╔╝██║██║ ╚████║╚██████╔╝\n");
	printf("       ╚═════╝ ╚═════╝ ╚═════╝ ╚══════╝    ╚═════╝  ╚═════╝ ╚═╝╚══════╝╚═════╝ ╚═╝╚═╝  ╚═══╝ ╚═════╝ \n");
	printf("                            Process Memory Tools C++ - Family { CODE BUILDING }\n");
	printf("\n");
}

void SetTitle() {
	SetConsoleTitle("Process Memory Tools C++ - Family { CODE BUILDING }");
	system("color 0A");
	printf("\n");
	printf("       ██████╗ ██████╗ ██████╗ ███████╗    ██████╗ ██╗   ██╗██╗██╗     ██████╗ ██╗███╗   ██╗ ██████╗ \n");
	printf("      ██╔════╝██╔═══██╗██╔══██╗██╔════╝    ██╔══██╗██║   ██║██║██║     ██╔══██╗██║████╗  ██║██╔════╝ \n");
	printf("      ██║     ██║   ██║██║  ██║█████╗      ██████╔╝██║   ██║██║██║     ██║  ██║██║██╔██╗ ██║██║  ███╗\n");
	printf("      ██║     ██║   ██║██║  ██║██╔══╝      ██╔══██╗██║   ██║██║██║     ██║  ██║██║██║╚██╗██║██║   ██║\n");
	printf("      ╚██████╗╚██████╔╝██████╔╝███████╗    ██████╔╝╚██████╔╝██║███████╗██████╔╝██║██║ ╚████║╚██████╔╝\n");
	printf("       ╚═════╝ ╚═════╝ ╚═════╝ ╚══════╝    ╚═════╝  ╚═════╝ ╚═╝╚══════╝╚═════╝ ╚═╝╚═╝  ╚═══╝ ╚═════╝ \n");
	printf("                            Process Memory Tools C++ - Family { CODE BUILDING }\n");
	printf("\n");
	printf("CRÉDITOS:\n");
	printf("Programador			-> Guilherme Lima\n");
	printf("Mentor				-> SmoLL_iCe\n");
	printf("Solucionador de dúvidas e erros -> Define, Devecchi, Luan Devecchi, EuPoder, Bolard, Walison.\n");
	printf("\n");
	printf("FEATURES\n");
	printf(" • Listagem de processos em execução no sistema\n");
	printf(" • Listagem de Modulos em execução de um Processo\n");
	printf(" • Listagem de Threads em execução de um Processo especificado\n");
	printf(" • Get ID do Processo especificado\n");
	printf(" • Get Handle Process\n");
	printf(" • Get base address de um Modulo especificado\n");
	printf(" • Get tamanho de um Modulo especificado\n");
	printf(" • Get base address de um Ponteiro especificado\n");
	printf(" • Suspende a execução das Threads de um Processo especificado\n");
	printf(" • Retoma a execução das Threads de um Processo especificado\n");
	printf(" • Read Process Memory\n");
	printf(" • Write Process Memory\n");
}

```

Para utilizar o `UI.h` basta incluir a biblioteca no seu `Main.cpp` e depois executar a função seguindo o exemplo de código a seguir.
```cpp
#include "UI.h"

int main()
{
	// Apresenta uma UI de Welcome na inicialização
	SetTitle_lithe(); // Você pode alterar o modelo de acordo com sua preferencia no header UI.h
	getchar();
}
```

Você também pode criar os seus próprios modelos personalizados de UI através do site [patorjk](http://patorjk.com/software/taag/#p=display&h=0&v=0&f=ANSI%20Shadow&t=CODE%20BUILDING). 

**Eu recomendo as seguintes configurações:**
* Font: ANSI Shadow
* Character Width: Full
* Character Height: Full
<br />
![UIGenerator](https://github.com/guilhermelim/Process-Memory-Tools/blob/master/WIKI/UIGenerator.gif?raw=true)

# Uma breve apresentação do arquivo `MemoryTools.h`<br />
> Você irá encontrar todos os detalhes para a utilização deste cabeçalho no restante da documentação.