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

