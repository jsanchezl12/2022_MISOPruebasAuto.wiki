## Pros y contras Pruebas de extremo a extremo  (Cypres y Kraken)
[Home](https://github.com/jsanchezl12/2022_MISOPruebasAuto/wiki)

### Cypress
|                     Pros                   |                  Contras                |
| ------------------------------------------ | --------------------------------------- |
| Facilidad en la instalación                |  Falta de herramienta (inspector) más preciso en la identificación de selectores |
| Facilidad al momento de usar               |  Problemas al momento de tomar screen shots y evidencia de las pruebas           |
| El hot Reload                              |  Que la version libre te¡iene limitaciones en cuanto a uso y funcionalidades     |
| Documentación extensa                      |  Solo funciona con JavaScript                                                    |
| Su sintaxis es muy intuitiva               |  No permite trabajar con mouseover                                               |
| Sintaxis simple y con pocas lineas         |  No se adapta de buena manera en un modelo Page Object Model                     |
| Ejecuciones rapidas                        |  Solo funciona para web                                                          |

### Kraken
|                     Pros                   |                  Contras                |
| ------------------------------------------ | --------------------------------------- |
| Que se integra con BDD                     |  Dificil de instalar                                                             |
| Multi hilo                                 |  Dificil de ejecutar                                                             |
| Funciona para web y para movil             |  No existe documentación clara                                                   |
| La forma de escribir los escenarios es entendible para personas no tecnicas |  no se puede estructurar en set de pruebas      |
| Sus escenarios son reutilizables           |  Es poco amigable con el usuario                                                 |

## Pros y contras Pruebas Validación de datos  (Mokaroo y Faker JS)

### Mockaroo
|Pros|Contras|
|----|--------|
|Se puede generar un archivo de gran variedad de tipos (JSON, CSV, SQL, XML, etc.) |La configuracion a veces lleva mas tiempo de lo normal|
|Se puede generar varios tipos de representacion de datos|Tiene varios tipos de representacion de datos pero no son suficientes|
|Se puede crear un api que permita generar datos aleatorios con solo un llamado|Se debe crear una cuenta para poder generar un API de generacion de datos|
|Se pueden tener varios esquemas de datos||
|Se puede tener una cantidad X de datos||

### Faker JS
|Pros|Contras|
|----|--------|
|Es muy facil de manejar|Tiene gran variedad de datos pero no son suficientes.|
|Solo se debe importar un paquete ||
|Para generar un valor aleatorio solo se debe llamar a la funcion y elegir un tipo||
|Permite generar muchos tipos de valores||

## Pros y contras Pruebas de represión visual  (Resemble JS y Backstop JS)

### Resemble JS
|Pros|Contras|
|----|--------|
|Fácil de instalar | Incompatibilidad con algunas versiones de Node JS| 
|Uso de código abierto |Muy poca documentación|
|Practica a la hora de implementar |Algunas funcionalidades son complicadas en sistemas operativos como macOS|
|Scripts Fáciles de entender| La interface de los reportes son poco amigables |

### Backstop JS
|Pros|Contras|
|----|--------|
|Fácil de instalar y de implementar|Poca documentación|
|No consume muchos recursos de la maquina|En algunas versiones de Node js no es compatible|
|Sus scripts son fáciles de entender|Los reportes son complicados de entender|
|Genera un reporte completo|El log de trazabilidad es poco disiente|

## Pros y contras Pruebas Exploratorias de reconocimiento (Monheys y Rippers)

### Monkeys
|Pros|Contras|
|----|--------|
| Fácil en su instalación, es muy intuitiva. | Necesita de Cypress para su ejecución |
| La implementacion de scripts se ajusta a la herramienta cypress   | Es un poco complicado entender la lógica de implementación del código|
| Los archivos de configuración establecen parámetros necesarios para la ejecución de una prueba.| No existe mejoramiento o evolución de aprendizaje cuando se ejecuta el "monkey" en varias pruebas.|
| Existe extensa documentación basada en cypress| Algunas pruebas fallan debido a la aleatoriedad de las pruebas|
| Inclusión y uso de selectores que permiten reducir el porcentaje de error y realizar una prueba con mayor interacción.  |  Los resultados de las pruebas se ven en consola|

### Rippers
|Pros|Contras|
|----|--------|
| Fácil en su instalación| Solo se puede configurar para un lenguaje en específico                  |
| Entrega un arbol binario de pruebas |  Toma bastante tiempo en correr las pruebas no handless|
| No necesita de muchas librerías en node ni depende de una herramienta externa |  El reporte de de resultados no es muy diciente ni se generan gráficos amigables                |
| Se puede probar en diferentes navegadores de exploración| Genera screenshot sin un formato visible |