# Solucions als Exercicis DWES

Aquesta pàgina conté les solucions als [exercicis proposats](Exercicis.md).

## Solució Exercici 1: Hola Món en PHP

```php
<?php
echo "Hola Món";
?>
```

O simplement:

```php
<?php
echo "Hola Món";
```

## Solució Exercici 2: Variables i Tipus de Dades

```php
<?php
// Declaració de variables
$text = "Hola, sóc un string";
$enter = 42;
$decimal = 3.14;
$boolea = true;

// Mostrar tipus de variables
echo "Variable text:\n";
var_dump($text);

echo "\nVariable enter:\n";
var_dump($enter);

echo "\nVariable decimal:\n";
var_dump($decimal);

echo "\nVariable boolea:\n";
var_dump($boolea);

// Concatenació
$nom = "Joan";
$edat = 25;
echo "\nEl meu nom és " . $nom . " i tinc " . $edat . " anys.";
?>
```

## Solució Exercici 3: Arrays

```php
<?php
// Array indexat
$fruites = ["poma", "plàtan", "taronja", "maduixa", "raïm"];

echo "Array de fruites:\n";
print_r($fruites);

// Array associatiu
$persona = [
    "nom" => "Maria",
    "edat" => 30,
    "ciutat" => "Barcelona"
];

echo "\nArray de persona:\n";
print_r($persona);

// Recórrer array indexat
echo "\nFruites:\n";
foreach ($fruites as $fruita) {
    echo "- $fruita\n";
}

// Recórrer array associatiu
echo "\nDades de la persona:\n";
foreach ($persona as $clau => $valor) {
    echo "$clau: $valor\n";
}
?>
```

## Solució Exercici 4: Estructures de Control

```php
<?php
// If-else per verificar parell o senar
$numero = 15;

if ($numero % 2 == 0) {
    echo "$numero és parell\n";
} else {
    echo "$numero és senar\n";
}

// Bucle for de 1 a 10
echo "\nNúmeros de l'1 al 10:\n";
for ($i = 1; $i <= 10; $i++) {
    echo "$i ";
}

// Bucle while de 10 a 1
echo "\n\nComptant enrere de 10 a 1:\n";
$j = 10;
while ($j >= 1) {
    echo "$j ";
    $j--;
}
?>
```

## Solució Exercici 5: Funcions

```php
<?php
// Funció per calcular l'àrea d'un rectangle
function areaRectangle($base, $altura) {
    return $base * $altura;
}

// Funció per trobar el major de tres números
function maxTresNumeros($a, $b, $c) {
    return max($a, $b, $c);
}

// Funció per comprovar si un número és primer
function esPrimer($num) {
    if ($num < 2) {
        return false;
    }
    
    for ($i = 2; $i <= sqrt($num); $i++) {
        if ($num % $i == 0) {
            return false;
        }
    }
    
    return true;
}

// Proves
echo "Àrea rectangle (5x3): " . areaRectangle(5, 3) . "\n";
echo "Major de 15, 23, 8: " . maxTresNumeros(15, 23, 8) . "\n";
echo "17 és primer? " . (esPrimer(17) ? "Sí" : "No") . "\n";
echo "20 és primer? " . (esPrimer(20) ? "Sí" : "No") . "\n";
?>
```

## Solució Exercici 6: Formularis

**formulari.html:**
```html
<!DOCTYPE html>
<html lang="ca">
<head>
    <meta charset="UTF-8">
    <title>Formulari</title>
</head>
<body>
    <h1>Formulari de contacte</h1>
    <form action="processar.php" method="post">
        <label for="nom">Nom:</label>
        <input type="text" id="nom" name="nom" required><br><br>
        
        <label for="email">Email:</label>
        <input type="email" id="email" name="email" required><br><br>
        
        <label for="edat">Edat:</label>
        <input type="number" id="edat" name="edat" required><br><br>
        
        <label for="comentaris">Comentaris:</label><br>
        <textarea id="comentaris" name="comentaris" rows="4" cols="50"></textarea><br><br>
        
        <input type="submit" value="Enviar">
    </form>
</body>
</html>
```

**processar.php:**
```php
<?php
if ($_SERVER["REQUEST_METHOD"] == "POST") {
    $nom = htmlspecialchars($_POST['nom']);
    $email = htmlspecialchars($_POST['email']);
    $edat = htmlspecialchars($_POST['edat']);
    $comentaris = htmlspecialchars($_POST['comentaris']);
    
    echo "<h2>Dades rebudes:</h2>";
    echo "<p><strong>Nom:</strong> $nom</p>";
    echo "<p><strong>Email:</strong> $email</p>";
    echo "<p><strong>Edat:</strong> $edat</p>";
    echo "<p><strong>Comentaris:</strong> $comentaris</p>";
} else {
    echo "Accés no vàlid";
}
?>
```

## Solució Exercici 7: Sessions i Cookies

**login.php:**
```php
<?php
session_start();

if ($_SERVER["REQUEST_METHOD"] == "POST") {
    $usuari = $_POST['usuari'];
    $contrasenya = $_POST['contrasenya'];
    
    // Validació simple (en producció, usar base de dades i hash)
    if ($usuari == "admin" && $contrasenya == "1234") {
        $_SESSION['usuari'] = $usuari;
        header("Location: privat.php");
        exit();
    } else {
        $error = "Credencials incorrectes";
    }
}
?>
<!DOCTYPE html>
<html lang="ca">
<head>
    <meta charset="UTF-8">
    <title>Login</title>
</head>
<body>
    <h1>Iniciar Sessió</h1>
    <?php if (isset($error)) echo "<p style='color:red;'>$error</p>"; ?>
    <form method="post">
        <label>Usuari:</label>
        <input type="text" name="usuari" required><br><br>
        <label>Contrasenya:</label>
        <input type="password" name="contrasenya" required><br><br>
        <input type="submit" value="Entrar">
    </form>
</body>
</html>
```

**privat.php:**
```php
<?php
session_start();

if (!isset($_SESSION['usuari'])) {
    header("Location: login.php");
    exit();
}
?>
<!DOCTYPE html>
<html lang="ca">
<head>
    <meta charset="UTF-8">
    <title>Àrea Privada</title>
</head>
<body>
    <h1>Benvingut, <?php echo $_SESSION['usuari']; ?>!</h1>
    <p>Aquesta és una pàgina protegida.</p>
    <a href="logout.php">Tancar sessió</a>
</body>
</html>
```

**logout.php:**
```php
<?php
session_start();
session_destroy();
header("Location: login.php");
exit();
?>
```

## Solució Exercici 8: Connexió a Base de Dades

```php
<?php
// Connexió a la base de dades
$servername = "localhost";
$username = "root";
$password = "";
$dbname = "testdb";

try {
    $conn = new PDO("mysql:host=$servername;dbname=$dbname", $username, $password);
    $conn->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
    
    // Crear taula
    $sql = "CREATE TABLE IF NOT EXISTS usuaris (
        id INT(6) UNSIGNED AUTO_INCREMENT PRIMARY KEY,
        nom VARCHAR(50) NOT NULL,
        email VARCHAR(50) NOT NULL
    )";
    $conn->exec($sql);
    
    // Inserir registre
    $sql = "INSERT INTO usuaris (nom, email) VALUES (:nom, :email)";
    $stmt = $conn->prepare($sql);
    $stmt->execute(['nom' => 'Joan Garcia', 'email' => 'joan@example.com']);
    
    // Consultar registres
    $sql = "SELECT * FROM usuaris";
    $stmt = $conn->query($sql);
    $usuaris = $stmt->fetchAll(PDO::FETCH_ASSOC);
    
    // Mostrar en taula HTML
    echo "<table border='1'>";
    echo "<tr><th>ID</th><th>Nom</th><th>Email</th></tr>";
    foreach ($usuaris as $usuari) {
        echo "<tr>";
        echo "<td>" . $usuari['id'] . "</td>";
        echo "<td>" . $usuari['nom'] . "</td>";
        echo "<td>" . $usuari['email'] . "</td>";
        echo "</tr>";
    }
    echo "</table>";
    
} catch(PDOException $e) {
    echo "Error: " . $e->getMessage();
}

$conn = null;
?>
```

## Solució Exercici 9: Programació Orientada a Objectes

```php
<?php
// Classe Persona
class Persona {
    protected $nom;
    protected $edat;
    
    public function __construct($nom, $edat) {
        $this->nom = $nom;
        $this->edat = $edat;
    }
    
    public function saludar() {
        return "Hola, sóc " . $this->nom;
    }
    
    public function cumpleaños() {
        $this->edat++;
        return "Feliç aniversari! Ara tinc " . $this->edat . " anys.";
    }
    
    public function getEdat() {
        return $this->edat;
    }
}

// Classe Estudiant
class Estudiant extends Persona {
    private $matricula;
    private $curs;
    
    public function __construct($nom, $edat, $matricula, $curs) {
        parent::__construct($nom, $edat);
        $this->matricula = $matricula;
        $this->curs = $curs;
    }
    
    public function estudiar() {
        return $this->nom . " està estudiant " . $this->curs;
    }
    
    public function getInfo() {
        return "Estudiant: " . $this->nom . 
               ", Matrícula: " . $this->matricula . 
               ", Curs: " . $this->curs;
    }
}

// Proves
$persona = new Persona("Maria", 25);
echo $persona->saludar() . "\n";
echo $persona->cumpleaños() . "\n";

$estudiant = new Estudiant("Joan", 20, "E2024001", "DWES");
echo $estudiant->saludar() . "\n";
echo $estudiant->estudiar() . "\n";
echo $estudiant->getInfo() . "\n";
?>
```

## Solució Exercici 10: API REST

```php
<?php
header("Content-Type: application/json");

// Simulació de base de dades
$usuaris = [
    1 => ["id" => 1, "nom" => "Joan", "email" => "joan@example.com"],
    2 => ["id" => 2, "nom" => "Maria", "email" => "maria@example.com"]
];

// Obtenir mètode HTTP
$method = $_SERVER['REQUEST_METHOD'];

// Processar segons el mètode
switch ($method) {
    case 'GET':
        // Obtenir tots els usuaris o un específic
        if (isset($_GET['id'])) {
            $id = $_GET['id'];
            if (isset($usuaris[$id])) {
                echo json_encode($usuaris[$id]);
            } else {
                http_response_code(404);
                echo json_encode(["error" => "Usuari no trobat"]);
            }
        } else {
            echo json_encode(array_values($usuaris));
        }
        break;
        
    case 'POST':
        // Crear nou usuari
        $data = json_decode(file_get_contents("php://input"), true);
        
        if (isset($data['nom']) && isset($data['email'])) {
            $nouId = max(array_keys($usuaris)) + 1;
            $nouUsuari = [
                "id" => $nouId,
                "nom" => $data['nom'],
                "email" => $data['email']
            ];
            $usuaris[$nouId] = $nouUsuari;
            
            http_response_code(201);
            echo json_encode($nouUsuari);
        } else {
            http_response_code(400);
            echo json_encode(["error" => "Dades incompletes"]);
        }
        break;
        
    case 'PUT':
        // Actualitzar usuari
        $data = json_decode(file_get_contents("php://input"), true);
        
        if (isset($data['id']) && isset($usuaris[$data['id']])) {
            if (isset($data['nom'])) {
                $usuaris[$data['id']]['nom'] = $data['nom'];
            }
            if (isset($data['email'])) {
                $usuaris[$data['id']]['email'] = $data['email'];
            }
            echo json_encode($usuaris[$data['id']]);
        } else {
            http_response_code(404);
            echo json_encode(["error" => "Usuari no trobat"]);
        }
        break;
        
    case 'DELETE':
        // Eliminar usuari
        $data = json_decode(file_get_contents("php://input"), true);
        
        if (isset($data['id']) && isset($usuaris[$data['id']])) {
            unset($usuaris[$data['id']]);
            http_response_code(204);
        } else {
            http_response_code(404);
            echo json_encode(["error" => "Usuari no trobat"]);
        }
        break;
        
    default:
        http_response_code(405);
        echo json_encode(["error" => "Mètode no permès"]);
        break;
}
?>
```

---

Torna a la [pàgina d'exercicis](Exercicis.md).
