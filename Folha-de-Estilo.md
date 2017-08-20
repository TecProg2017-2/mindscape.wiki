#### 0. Sumário

[1. Nomeação](#1-nomeação)

[2. Formatação](#2-formatação)
    
[3. Comentários](#3-comentários)

[4. Boas Práticas](#4-boas-práticas)

-----

#### 1. Nomeação

**1.1.** Usar camelCase para nomear atributos.

``` C++

    // Exemplo bom
    string studentName;
  

    // Exemplo ruim
    string studentname;

```

**1.2.** Usar camelCase para nomear métodos e parâmetros.

``` C++

    // Exemplo bom
    void setStudentName(int studentName){
        this.studentName = studentName;
    }

    // Exemplo ruim
    void setstudentname(int studentname){
        this.studentName = studentname;
    }
```

**1.3.** Todo nome de método deve expressar verbalmente o que ele faz.

``` C++

    // Exemplo bom
    private void registerUser(User user){
        UserDAO userDAO = new UserDAO();

        userDAO.saveUser(user);
    }

    // Exemplo ruim
    private void userRegistration(User user){
        UserDAO userDAO = new UserDAO();

        userDAO.saveUser(user);
    }

```

**1.4.** Usar PascalCase para nomear classes e interfaces.

``` Java

    // Exemplo bom
    public class EventException extends Exception{
        public EventException(String message){
            super(message);
        }
    }

    // Exemplo ruim
    public class eventexception extends Exception{
        public EventException(String message){
            super(message);
        }
    }
```

**1.5.** Usar nomes significativos para nomear atributos. Abreviações não devem ser usadas.

``` C++

    // Exemplo bom
    string playButtonText;

    // Exemplo ruim
    Button pBT;

```

**1.6.**  Não devem haver nomes de atributos com apenas um caractere, como `a`, `b`, `c`. Exceto para o caractere `i` em loops. 

``` C++

    // Exemplo bom
    Button playButton;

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
    string urlPost = https://google/api/save;

    // Exemplo ruim
    string URLPost = https://google/api/save;

```

**[[Voltar ao topo|Folha-de-Estilo#Folha-de-Estilo]]**


#### 2. Formatação

**2.1.** Usar TAB para indentar, com tamanho 4.

``` C++
    
    // Exemplo bom
    string getStudentName(){
        return studentName;
    }

    // Exemplo ruim
    string getStudentName(){
    return studentName;
    }
```

**2.2.** Usar uma linha em branco para separar grupos lógicos.

``` C++

    // Exemplo bom
   

    // Exemplo ruim
   

```

**2.3.** Linhas devem possuir no máximo 80 caracteres.

``` C++

    // Exemplo bom
    string convertStudentToJson(Student studentToSave){
        JSONStringer studentJson = new JSONStringer();
        try{
            studentJson.object()
               .key("id").value(studentToSave.getId())
               .key("name").value(studentToSave.getName())
               .key("institution").value(studentToSave.getInstitution())
               .key("rate").value(studentToSave.getRate())
               .key("group").value(studentToSave.getGroup())
               .key("class").value(studentToSave.getClass())
               .key("photoPath").value(studentToSave.getPhotoPath())
               .endObject();
        }catch (JSONException e){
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

**2.4.** A chave de abertura de um método, loop ou estrutura condicional, deve estar na mesma linha, e a chave de fechamento deve estar um nível atrás do código.

``` C++

    // Exemplo bom
     std::list<Group> getClassGroups(){
        return groups;
    }

    // Exemplo ruim
     std::list<Group> getClassGroups()
    {
        return groups;
    }

```

**2.5.** Deve haver espaços entre operadores, comparadores, `=`, `:` e `?`.

``` C++
    
    // Exemplo bom
    void setClassIdOwner(int idOwner){
        this.idOwner = idOwner;
    }

    // Exemplo ruim
    void setClassIdOwner(int idOwner){
        this.idOwner=idOwner;
    }

```

**2.6.** Não deve haver espaços depois de `(`, `[` e antes de `)`, `]`.

``` C++

    // Exemplo bom
    void setRate(int rate){
        this.rate = rate;
    }

    // Exemplo ruim
    void setRate  ( int rate ) {
        this.rate = rate;
    }

``` 

**2.7.** Em loops, deve haver espaço depois do ponto e vírgula.

``` C++

    // Exemplo bom
    for(i = 0; i < players.size(); i++){
        for(int j = 0; j < players.size() - 1; j++){
            if(player.get(j) > player.get(j + 1)){
	        Player auxiliarPlayer = player.get(j);
                players.set(j, players.get(j+1));
		players.set(j+1, auxiliarPlayer);
	    }
	}
    }

    // Exemplo ruim
    for(i = 0;i < players.size();i++){
        for(int j = 0; j < players.size() - 1; j++){
            if(player.get(j) > player.get(j + 1)){
	        Player auxiliarPlayer = player.get(j);
                players.set(j, players.get(j+1));
		players.set(j+1, auxiliarPlayer);
	    }
	}
    }
```
**2.8.** Não deve haver espaços depois do nome do método e depois de `for`, `if`, `else if` e `switch`.

``` C++

    // Exemplo bom
    bool getUserLoginStatus(){
       bool isUserLoggedIn = false;
       LoginUtility loginUtility.getIntance();

       if(loginUtility.hasUserLoggedIn()){
            isUserLoggedIn = true;
        }
        else{
            isUserLoggedIn = false;
        }
        
        return isUserLoggedIn;
    }

    // Exemplo ruim
    bool getUserLoginStatus () {
       bool isUserLoggedIn = false;
       LoginUtility loginUtility.getInstance();

       if(loginUtility.hasUserLoggedIn()) {
            isUserLoggedIn = true;
        }
        else {
            isUserLoggedIn = false;
        }
        
        return isUserLoggedIn;
    }

```


**[[Voltar ao topo|Folha-de-Estilo#folha-de-estilo]]**

#### 3. Comentários

**3.1.** Os comentários devem ter a mesma indentação do código.

``` C++
    
    // Exemplo bom
    // Set the required name for class Game, replacing the default name
    Game game = new Game("Mind Scape");

    // Exemplo ruim
    // Set the required name for class Game, replacing the default name
        Game game = new Game("Mind Scape");

```

**3.2.** Os comentários devem ser escritos na mesma linguagem do código.

**3.3.** Sempre deve ser usado `//` para comentários de uma linha e nunca  `/*` ... `*/`.

``` C++

    // Exemplo bom
    //File: Game.cpp
    //Purpose: Contains methods to game class' management

    // Exemplo ruim
    /**
    * File: Game.cpp
    * Purpose: Contains methods to game class' management
    */
```


**[[Voltar ao topo|Folha-de-Estilo#folha-de-estilo]]**

#### 4. Boas Práticas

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
        } catch (JSONException e) {
            e.printStackTrace();
        }
        return studentJson.toString();
    }
```

