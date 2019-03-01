# Abrindo o Projeto
Neste tópico iremos abordar os primeiros passos ao abrir o projeto, explicar algumas características relacionadas a organização das pastas, códigos assim como também ações que você deve tomar para garantir que tudo vai está funcionando corretamente.

Você pode começar fazendo o 🔗[download do projeto através deste link](https://github.com/guilhermelim/Process-Memory-Tools/archive/master.zip) ou diretamente na pagina principal pressionando o botão `Clone or download > Download ZIP`
![Fazendo o Download do Projeto](https://github.com/guilhermelim/Process-Memory-Tools/blob/master/WIKI/Download_Projeto.gif?raw=true)
<br />

Após ter efetuado o download utilize um descompactador de arquivos de sua preferencia para extrair os arquivos compactado no formato ZIP.
![Descompactar o Arquivo ZIP](https://github.com/guilhermelim/Process-Memory-Tools/blob/master/WIKI/Descompactar_Projeto.gif?raw=true)
> Recomendo a utilização do 🔗[Bandizip](https://www.bandisoft.com/bandizip), que embora não seja tão popular como o seu concorrente mais forte 🔗[WinRAR](https://www.win-rar.com/download.html) o mesmo oferece melhor desempenho e uma quantidade superior de suporte a variedades de tipos de arquivos diferentes.
<br />

Com o projeto aberto para garantir que tudo vai funcionar corretamente é importante certificasse que nas propriedades de configuração geral em padrões do projeto você esteja utilizando Conjunto de Caracteres Multibyte. Com o botão direito do mouse no projeto navegue até: `Process Memory Tools > 🔧 Propriedades > Propriedades de Configuração > Geral > Padrões do Projeto > Conjunto de Caracteres: Usar Conjunto de Caracteres Multibyte`
![Usar Conjunto de Caracteres Multibyte](https://github.com/guilhermelim/Process-Memory-Tools/blob/master/WIKI/Conjunto_de_Caracteres.gif?raw=true)
<br />

# Estrutura de Pastas do Projeto
<h3 align="lest">
  <img src="https://github.com/guilhermelim/Process-Memory-Tools/blob/master/WIKI/Estrutura_do_Projeto.png?raw=true" alt="Estrutura de Pastas do Projeto" width="157" height="235.5" />
</h3>

No Projeto há apenas trés arquivos relevantes que você certamente irá abrir, ler, alterar e utilizar são eles: `Main.cpp`, `UI.h`, `MemoryTools.h`.
<br />
 - Uma breve apresentação do arquivo `Main.cpp`<br />

De principio o `Main.cpp` pode parecer complicado de entender devido a quantidade de Hotkeys implementadas. Mas não se preocupe, elas foram feitas para poupar o seu trabalho e se você desejar, fique a vontade para apagar todas as hotkeys e posteriormente implementá-las ou não a sua maneirei.

```cpp
//	INCLUDES
#include "pch.h"
#include <iostream>
#include "MemoryTools.h"
#include "UI.h"
#include <Windows.h>
#include <thread>
                                                                                                                                                                                                                                 
//	Program Settings
using namespace std;

DWORD PROCESS_ID;
BOOL  dwFlagThreadsStatus = true;	// Flag de Status de Threads (TRUE -> ResumeThreads | FALSE -> SuspendThreads)

//	HOTKEYS
#pragma region Hotkeys
void HotkeySuspend() {
	bool CheckPress;
	while (true) {

		if (GetAsyncKeyState(VK_SHIFT) < 0 && GetAsyncKeyState(VK_F1) < 0) {
			if (CheckPress == true) {
				CheckPress = false;
				if (dwFlagThreadsStatus == true) {
					SuspendThreads(PROCESS_ID);
					dwFlagThreadsStatus = false;
				}
			}
		}
		else
		{
			CheckPress = true;
		}
	}
}
void HotkeyResume() {
	bool CheckPress;
	while (true) {

		if (GetAsyncKeyState(VK_SHIFT) < 0 && GetAsyncKeyState(VK_F2) < 0) {
			if (CheckPress == true) {
				CheckPress = false;
				if (dwFlagThreadsStatus == false) {
					ResumeThreads(PROCESS_ID);
					dwFlagThreadsStatus = true;
				}
			}
		}
		else
		{
			CheckPress = true;
		}
	}
}
void HotkeyPress() {
	bool CheckPress;
	while (true) {

		if (GetAsyncKeyState(VK_SHIFT) < 0) {
			if (CheckPress == true) {
				CheckPress = false;
				// Codigo aqui ...
			}
		}
		else
		{
			CheckPress = true;
		}
	}
}

// Comandos de Hotkeys
void SuspendThread() {
	std::thread t1(HotkeySuspend); // Executa Thread
	t1.detach(); // desanexar t1 do thread principal
}
void ResumeThread() {
	std::thread t1(HotkeyResume); // Executa Thread
	t1.detach(); // desanexar t1 do thread principal
}
void HotkeyPressThread() {
	std::thread t1(HotkeyPress); // Executa Thread
	t1.detach(); // desanexar t1 do thread principal
}
#pragma endregion

int main()
{
	// Aprensenta uma UI de Welcome na inicializacao
	SetTitle_lithe(); // - Altera o modelo de acordo com sua preferencia no header UI.h
	
	// Declarando o Process Memory Tools
	const char PROCESS_NAME[] = "Game.exe";		// Digite o nome do seu processo.
	PROCESS_ID = GetProcessID(PROCESS_NAME);	// Pega o PID do processo especificado.

	if (PROCESS_ID == 0) {				// Verifica se o processo existe.
		printf(" O processo '%s' não está em execução, abra e tente novamente!", PROCESS_NAME);
		getchar();
		return 0;				// Fecha o programa caso o processo não sejá encontrado.
	}

	printf("Processo encontrado!\nNome: %s\t\tPID: %d\n", PROCESS_NAME, PROCESS_ID);
	
	// Inicia Hotkeys Para Pausar e Retomar as Threads do processo.
	SuspendThread();
	ResumeThread();
	printf("Hotkey SuspendThread: ATIVADA");
	printf("Hotkey ResumeThread: ATIVADA");
	
	getchar();					// Espera até que alguma tecla sejá precionada.
}

```

Iremos realizar uma breve analise de todo o código para esclarecimento.

* **Includes**
  * `#include "pch.h"` ->  Este cabeçalho é responsável por incluir cabeçalhos padrões no _Main.cpp_. Isso evita um código surjo. Você pode obter mais detalhes a respeito no tópico [Arquivos de Cabeçalho](https://github.com/guilhermelim/Process-Memory-Tools).   
  * `#include "MemoryTools.h"` ->  Este cabeçalho é responsável por todas as funções de leitura e manipulação da memoria. 
  * `#include "UI.h"` ->  Este cabeçalho é responsável por criar e apresentar telas de boas vindas. Você pode obter mais detalhes a respeito no tópico [Arquivos de Cabeçalho](https://github.com/guilhermelim/Process-Memory-Tools).
![UI Welcome](https://github.com/guilhermelim/Process-Memory-Tools/blob/master/WIKI/Welcome.gif?raw=true )
 
`DWORD PROCESS_ID;` - > Declara a variável responsável por armazenar o ID do seu processo.


> Na maior parte do tempo será principalmente este o arquivo que você irá utilizar para desenvolver o seu cheat.


