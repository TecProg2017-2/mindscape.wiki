## 0. Sumário

[1. Nomeação](#1-nomeação)

[2. Formatação](#2-formatação)

[3. Comentários](#3-comentários)
* [3.1 Geral](#31-geral)
* [3.2 Arquivos](#32-arquivos)
* [3.3 Classes](#33-classes)
* [3.4 Programas](#34-programas)
* [3.5 Variáveis](#35-variáveis)
* [3.6 Parágrafos](#36-parágrafos)
* [3.7 Estrutura de Controle](#37-estrutura-de-controle)
* [3.8 Rotinas](#38-rotinas)



[4. Boas Práticas](#4-boas-práticas)

[5. Assertivas](#5-assertivas)

[5. Log]()


-----

## 1. Nomeação

**1.1.** Usar snake_case para nomear atributos.

``` C++

    // Exemplo bom
    string student_name;
  

    // Exemplo ruim
    string studentname;

```

**1.2.** Usar snake_case para nomear métodos e parâmetros.

``` C++

    // Exemplo bom
    void set_student_name(int student_name) {
        this.student_name = student_name;
    }

    // Exemplo ruim
    void setstudentname(int studentname) {
        this.studentName = studentname;
    }
```

**1.3.** Todo nome de método deve expressar verbalmente o que ele faz.

``` C++

    // Exemplo bom
    void register_user(User user) {
        UserDAO user_DAO = new UserDAO();

        user_DAO.save_user(user);
    }

    // Exemplo ruim
    void user_registration(User user) {
        UserDAO user_DAO = new UserDAO();

        user_DAO.save_user(user);
    }

```

**1.4.** Usar PascalCase para nomear classes e interfaces.

``` Java

    // Exemplo bom
    class EventException : public Exception {
        ...

    }

    // Exemplo ruim
    class eventexception : public Exception {
        ...

    }
```

**1.5.** Usar nomes significativos para nomear atributos. Abreviações não devem ser usadas.

``` C++

    // Exemplo bom
    string play_button_text;

    // Exemplo ruim
    Button pbt;

```

**1.6.**  Não devem haver nomes de atributos com apenas um caractere, como `a`, `b`, `c`. Exceto para o caractere `i` em loops. 

``` C++

    // Exemplo bom
    Button play_button;

    // Exemplo ruim
    Button b;

```

**1.7.** Constantes devem ser escritas SCREAMING_SNAKE_CASE.

``` C++

    // Exemplo bom
    const int MINIMUM_PASSWORD_HEIGHT = 6;

    // Exemplo ruim
    const int MINIMUMPASSWORDHEIGHT = 6;

```

**1.8.** Tratar acrônimos como palavras.

``` C++

    // Exemplo bom
    string url_post = https://google/api/save;

    // Exemplo ruim
    string URL_post = https://google/api/save;

```

**[[Voltar ao topo|Folha-de-Estilo]]**

-----
## 2. Formatação 

**2.1.** Usar TAB para indentar, com tamanho 4.

``` C++
    
    // Exemplo bom
    string get_student_name() {
        return student_name;
    }

    // Exemplo ruim
    string get_student_name() {
    return student_name;
    }
```

**2.2.** Usar uma linha em branco para separar grupos lógicos.

``` C++

    // Exemplo bom
    int img_flags = IMG_INIT_PNG;

    if (SDL_Init(SDL_INIT_VIDEO|SDL_INIT_AUDIO) < 0) {
        throw_error("SDL_Init");
    }

    if (!(IMG_Init(IMG_INIT_PNG) & img_flags)) {
        throw_error("IMG_Init");
    }

    // Exemplo ruim
    int img_flags = IMG_INIT_PNG;
    if (SDL_Init(SDL_INIT_VIDEO|SDL_INIT_AUDIO) < 0) {
        throw_error("SDL_Init");
    }
    if (!(IMG_Init(IMG_INIT_PNG) & img_flags)) {
        throw_error("IMG_Init");
    }

```

**2.3.** Linhas devem possuir no máximo 80 caracteres.

``` C++

    // Exemplo bom
    string convertStudentToJson(Student studentToSave) {
        JSONStringer studentJson = new JSONStringer();
        try {
            studentJson.object()
               .key("id").value(studentToSave.getId())
               .key("name").value(studentToSave.getName())
               .key("institution").value(studentToSave.getInstitution())
               .key("rate").value(studentToSave.getRate())
               .key("group").value(studentToSave.getGroup())
               .key("class").value(studentToSave.getClass())
               .key("photoPath").value(studentToSave.getPhotoPath())
               .endObject();
        }catch (JSONException e) {
            e.printStackTrace();
        }
        return studentJson.toString();
    }

    // Exemplo ruim
    string convertStudentToJson(Student studentToSave) {
        JSONStringer studentJson = new JSONStringer();
        try {
            studentJson.object().key("id").value(studentToSave.getId()).key("name").value(studentToSave.getName()).key("institution").value(studentToSave.getInstitution()).key("rate").value(studentToSave.getRate()).key("group").value(studentToSave.getGroup()).key("class").value(studentToSave.getClass()).key("photoPath").value(studentToSave.getPhotoPath()).endObject();
        } catch (JSONException e) {
            e.printStackTrace();
        }
        return studentJson.toString();
    }

```

**2.4.** A chave de abertura de um método, loop ou estrutura condicional, deve estar na mesma linha com um espaço da função, e a chave de fechamento deve estar um nível atrás do código.

``` C++

    // Exemplo bom
    std::list<Group> get_class_groups() {
        return groups;
    }

    // Exemplo ruim
    std::list<Group> get_class_groups()
    {
        return groups;
    }

```

**2.5.** Deve haver espaços entre operadores, comparadores, `=`, `:` e `?`.

``` C++
    
    // Exemplo bom
    void set_class_id_owner(int id_owner) {
        this.id_owner = id_owner;
    }

    // Exemplo ruim
    void set_class_id_owner(int id_owner) {
        this.id_owner=id_owner;
    }

```

**2.6.** Não deve haver espaços depois de `(`, `[` e antes de `)`, `]`.

``` C++

    // Exemplo bom
    void set_rate(int rate) {
        this.rate = rate;
    }

    // Exemplo ruim
    void set_rate  ( int rate ) {
        this.rate = rate;
    }

``` 

**2.7.** Em loops, deve haver espaço depois do ponto e vírgula.

``` C++

    // Exemplo bom
    for (i = 0; i < players.size(); i++) {
        for (int j = 0; j < players.size() - 1; j++) {
            if (player.get(j) > player.get(j + 1)) {
	        Player auxiliarPlayer = player.get(j);
                players.set(j, players.get(j+1));
		players.set(j+1, auxiliarPlayer);
	    }
	}
    }

    // Exemplo ruim
    for (i = 0;i < players.size();i++) {
        for (int j = 0; j < players.size() - 1; j++) {
            if (player.get(j) > player.get(j + 1)) {
	        Player auxiliarPlayer = player.get(j);
                players.set(j, players.get(j+1));
		players.set(j+1, auxiliarPlayer);
	    }
	}
    }
```
**2.8.** Deve haver espaços depois do nome do método e depois de `for`, `if`, `else if` e `switch`.

``` C++

    // Exemplo bom
    bool getUserLoginStatus() {
       bool isUserLoggedIn = false;
       LoginUtility loginUtility.getIntance();

       if (loginUtility.hasUserLoggedIn()) {
           isUserLoggedIn = true;
       }
       else {
           isUserLoggedIn = false;
       }
        
       return isUserLoggedIn;
    }

    // Exemplo ruim
    bool getUserLoginStatus(){
       bool isUserLoggedIn = false;
       LoginUtility loginUtility.getInstance();

       if (loginUtility.hasUserLoggedIn()){
            isUserLoggedIn = true;
       }
       else{
            isUserLoggedIn = false;
       }
        
       return isUserLoggedIn;
    }

```


**[[Voltar ao topo|Folha-de-Estilo]]**

-----
## 3. Comentários


### 3.1 Geral

**3.1.1.** Os comentários devem ter a mesma indentação do código.

``` C++
    
    // Exemplo bom
    // Set the required name for class Game, replacing the default name
    Game game = new Game("Mind Scape");

    // Exemplo ruim
    // Set the required name for class Game, replacing the default name
        Game game = new Game("Mind Scape");

```

**3.1.2.** Os comentários devem ser escritos em ingles.

``` C++
    
    // Exemplo bom
    // Create an component and add it to game class
    game.add_component(Component one);


    // Exemplo ruim
    // Cria um componente e adiciona a classe jogo
    game.add_component(Component one);

```

**3.1.3.** Sempre deve ser usado `//` para comentários de uma linha e nunca  `/*` ... `*/`, alem disso os comentários **não podem terminar com (ponto final)** e devem **começar com letra maiúscula**.

``` C++

    // Exemplo bom
    // File: Game.cpp
    // Purpose: Contains methods to game class' management

    // Exemplo ruim
    /**
    *  File: Game.cpp
    *  Purpose: Contains methods to game class' management
    */
```


### 3.2 Arquivos
**3.2.1.** Descrever no inicio o nome do arquivo, a licença, proposito e conteúdo do arquivo .

``` C++

    // Exemplo bom
    /** 
    * File: Game.cpp
    * Purpose: Contains methods to game class' management
    * 
    * MIT License
    * Copyright (c) 2017 MindScape
    *
    * THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE 
    * WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR 
    * COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR 
    * OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
    **/

    // Exemplo ruim
    // VOID

    
```



### 3.3 Classes
**3.3.1.** Deve ser descrito a abordagem de projeto utilizada, suas limitações, suposicoes de uso.

``` C++
    // Exemplo bom
    /** 
    * Abordagem de projeto
    * Limitações: "", ""
    * Suposições de uso
    **/
    class Game {

    }


    // Exemplo ruim
    class Game {

    }
    
```


**3.3.2.** Não documentar detalhes de implementação na interface.

``` C++
    // Exemplo bom
    // Exemplo ruim
    
```

### 3.4 Programas
**3.4.1.** 
```C++
//TODO
```

### 3.5 Variáveis
**3.5.1.** Caso uma linha seja extremamente complicada ou já ocorreu um erro posteriormente nela deve conter um comentário de uma linha explicando a mesma com um espaço do final do código.
```C++
    // Exemplo bom
    int insert_pos = 0; // Position to insert element in sorted part of array

    // Exemplo ruim
    int insert_pos = 0;
```

### 3.6 Parágrafos
**3.6.1.** Caso exita um grupo de linhas de código, documentar com uma ou duas linhas sobre a intenção do bloco.
```C++
    // Exemplo bom
    // Swap the roots
    oldRoot = root[0];
    root[0] = root[1];
    root[1] = oldRoot;

    // Exemplo ruim
    oldRoot = root[0];
    root[0] = root[1];
    root[1] = oldRoot;
```

### 3.7 Estrutura de Controle
**3.7.1.** Estruturas de decisão como **if** e **case**, pode-se comentar o motivo da decisão e um resumo do resultado obtido.
```C++
    // Exemplo bom
    if (*inputString != END_OF_STRING) {
    // read past comma and subsequent blanks to get to the next input field
        inputString++;
    }
   

    // Exemplo ruim
    if (*inputString != END_OF_STRING) {
        inputString++;
    }
    
```

**3.7.2.** Comentar final das estruturas de controle, principalmente quando são loops muito longos.
```C++
    // Exemplo bom
    if (*inputString != END_OF_STRING) {
    // read past comma and subsequent blanks to get to the next input field
        inputString++;

        while ((*inputString == ' ') && (*inputString != END_OF_STRING)) {
            inputString++;
        }
    } // if -- at end of string

   

    // Exemplo ruim
    if (*inputString != END_OF_STRING) {
    // read past comma and subsequent blanks to get to the next input field
        inputString++;

        while ((*inputString == ' ') && (*inputString != END_OF_STRING)) {
            inputString++;
        }
    } 
    
```
### 3.8 Rotinas
**3.8.1.** Devem estar acima do método e perto do mesmo. Na primeira linha deve conter um resumo do código explicando oque esse método faz no contexto do jogo e na segunda linha explicando o porque do trecho de código.

``` C++

    // Exemplo bom
    /**
    *  Resumo do código(oque esse método faz no contexto do jogo
    *  Porque
    *  @param player: ahgsdjahsd
    *  @param x: ahsgdkasjd
    *  @return descrever o retorno ( se a funcao for void descreva como "void") 
    **/ 
    move_x(Player player, x); 


    // Exemplo ruim
    codigo

```


**[[Voltar ao topo|Folha-de-Estilo]]**

-----
## 4. Boas Práticas

**4.1.** Use constantes ao invés de números e strings mágicas.

``` C++
    
    // Exemplo bom
    const double INVALID_LATITUDE = 91.0000;
    double latitude = INVALID_LATITUDE;

    // Exemplo ruim
    double latitude = 91.0000;
```

**4.2.** Um método deve realizar apenas uma tarefa.

``` C++
    
    // Exemplo bom
    string convertStudentToJson(Student student_to_save) {
        JSONStringer student_json = new JSONStringer();
        try {
            student_json.object()
               .key("id").value(student_to_save.getId())
               .key("name").value(student_to_save.getName())
               .key("institution").value(student_to_save.getInstitution())
               .key("rate").value(student_to_save.getRate())
               .key("group").value(student_to_save.getGroup())
               .key("class").value(student_to_save.getClass())
               .key("photoPath").value(student_to_save.getPhotoPath())
               .end_object();
        } catch (JSONException e) {
            e.printStackTrace();
        }
        return student_json.toString();
    }
```

**[[Voltar ao topo|Folha-de-Estilo]]**

-----
## 5. Assertivas

**5.1.** Use assertivas para documentar e verificar  precondições  e pós-condições.
```C++

// Exemplo bom
void copy_string_to_object(object* object, char* string) {
    assert(object != NULL);
    assert(object->my_string != NULL);
    assert(string != NULL);
    assert(object->string_lenght >= strlen(string);
    strcpy(object->my_string, string);

}

// Exemplo ruim
void copy_string_to_object(object* object, char* string) {
    strcpy(object->my_string, string);

}
```


**5.2.** Evitar incluir código executável em assertivas.
```C++

// Exemplo bom
Player* spider
assert(spider != NULL);


// Exemplo ruim
assert(spider->jump() != NULL);
```

**[[Voltar ao topo|Folha-de-Estilo]]**




