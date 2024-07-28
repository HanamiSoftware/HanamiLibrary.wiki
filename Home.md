![Logo-verticale](https://github.com/user-attachments/assets/ddcfa383-60e8-47d4-bc0d-013915016534)

### Hanami Software Coding Conventions

Hanami Software adotta le seguenti convenzioni di codifica per garantire coerenza, leggibilità e mantenibilità del codice. Le convenzioni si basano su PSR-4 e rispettano gli standard classici di PHP.

#### 1. **Namespace**
Il namespace deve seguire la struttura delle cartelle a partire dalla cartella `src/`. Il namespace radice è `Hanami`.

Esempio di struttura delle cartelle:
```
src/
|-- Models/
|   |-- UserModel.php
|-- Interfaces/
|   |-- DatabaseInterface.php
```

Esempio di namespace:
```php
namespace Hanami\Models;
```

#### 2. **Autoloading**
Il progetto utilizza PSR-4 per l'autoloading. La configurazione di Composer per l'autoloading sarà:

`composer.json`:
```json
{
    "autoload": {
        "psr-4": {
            "Hanami\\": "src/"
        }
    }
}
```

#### 3. **Nomi delle Classi**
I nomi delle classi devono essere in PascalCase (ogni parola inizia con una lettera maiuscola, senza caratteri di separazione).

Esempio:
```php
class UserModel
{
    // Contenuto della classe
}
```

#### 4. **Nomi delle Interfacce**
I nomi delle interfacce devono terminare con la parola "Interface" e seguire la convenzione PascalCase.

Esempio:
```php
interface DatabaseInterface
{
    public function connect();
    public function query($sql);
}
```

#### 5. **Nomi dei Metodi**
I nomi dei metodi devono essere in camelCase (la prima parola è in minuscolo, le parole successive iniziano con una lettera maiuscola).

Esempio:
```php
public function getUserName()
{
    // Contenuto del metodo
}
```

#### 6. **Nomi delle Variabili**
I nomi delle variabili devono essere in camelCase.

Esempio:
```php
$userName = "John Doe";
```

### Esempi di Codice

#### 1. **Esempio di Classe: UserModel**

```php
<?php

namespace Hanami\Models;

class UserModel
{
    private $id;
    private $userName;
    private $email;

    public function __construct($id, $userName, $email)
    {
        $this->id = $id;
        $this->userName = $userName;
        $this->email = $email;
    }

    public function getId()
    {
        return $this->id;
    }

    public function getUserName()
    {
        return $this->userName;
    }

    public function getEmail()
    {
        return $this->email;
    }

    public function setUserName($userName)
    {
        $this->userName = $userName;
    }

    public function setEmail($email)
    {
        $this->email = $email;
    }
}
```

#### 2. **Esempio di Interfaccia: DatabaseInterface**

```php
<?php

namespace Hanami\Interfaces;

interface DatabaseInterface
{
    public function connect();
    public function query($sql);
}
```

### Regole Generali

1. **Indentazione**: Utilizzare 4 spazi per l'indentazione. Non utilizzare tab.
2. **Lunghezza delle Linee**: Cercare di mantenere le linee di codice entro 80 caratteri. Se necessario, utilizzare le interruzioni di linea.
3. **Commenti**: Utilizzare commenti per spiegare codice complesso o importante. Utilizzare commenti di blocco (`/** */`) per la documentazione delle classi e dei metodi.

Esempio di commento di blocco:
```php
/**
* Questa classe rappresenta un utente nel sistema.
*/
class UserModel
{
    /**
     * Restituisce l'ID dell'utente.
     *
     * @return int
     */
    public function getId()
    {
        return $this->id;
    }
}
