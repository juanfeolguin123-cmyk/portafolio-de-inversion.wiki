Creamos 5 clases para el diagrama empezando con la clase "Activo" que es la base de todo el modelo, ya que representa cualquier instrumento financiero genérico y funciona para mostrar el valor de la inversión. A partir de esta clase se construye todo el sistema, ya que los demás componentes dependen directa o indirectamente de ella. 

La clase "Portafolio" se encarga del trabajo de gestión de las inversiones y activos del usuario. El portafolio mantiene el dinero disponible y una colección de activos junto con sus cantidades, lo que implica una relación directa con la clase Activo.

<img width="561" height="280" alt="image" src="https://github.com/user-attachments/assets/b90b93ac-85d4-47bd-94b1-f2d6ef0398e2" />

Se añade la clase "Transacción" que modela las operaciones realizadas sobre los activos funcionando para registrar y trazabilidad las operaciones de compra y venta calculando el costo total de la operación, sirviendo como un mecanismo que conecta las acciones del usuario con el portafolio y los activos involucrados.

<img width="720" height="560" alt="image" src="https://github.com/user-attachments/assets/c36ec2dc-d903-4e0a-949d-c39dd47deea6" />

Se crearon las clases "dividendo" que representa los pagos generados por ciertos activos; y "simulación" que integra los elementos anteriores para analizar el comportamiento del portafolio en distintos escenarios utilizando una lista de precios y un portafolio, sobre el cual ejecuta simulaciones que permiten observar cómo evolucionan las inversiones en el tiempo;

<img width="759" height="597" alt="image" src="https://github.com/user-attachments/assets/6a2fd30d-00a1-44db-8650-e28e2c0f9bb9" />

Finalmente, se agregaron las clases "Accion", "CDT" y "Bono", herencias de la clase Activo. Cada una representa un tipo específico de instrumento financiero con características propias: 
- Accion: incorpora la volatilidad y el pago de dividendos, 
- CDT: define un plazo y permite calcular rendimientos, y 
- Bono: incluye una tasa de interés con la que calcula intereses.

Estas clases extienden el comportamiento de Activo y permiten que el sistema maneje distintos tipos de inversiones de manera más detallada.

<img width="802" height="760" alt="image" src="https://github.com/user-attachments/assets/2e3d3652-37a7-40b6-b3dd-277bdddc14e4" />
