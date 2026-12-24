<picture><source media="(max-width: 999px)" srcset="screenshots/portada-movil.svg"><img src="screenshots/portada.svg" width="100%" alt="Facturas. Las compras de una constructora, de la orden al pago: qué se pidió, qué llegó y cuánto cobran, con cada papel al lado de sus datos. Hecho con JavaScript, IndexedDB, Supabase, Claude API y Playwright. En la imagen, se toca una factura en la lista y se abre su papel junto a los datos que la app sacó de él."></picture>

En una constructora los papeles llegan por todas partes: la foto de una factura por WhatsApp, un conduce firmado en la obra, una orden en PDF. Facturas los reúne en el teléfono, los compara entre sí y arma el pago listo para firmar.

Está en producción. Lo que se ve aquí es la app real con una constructora inventada: las obras, los proveedores y los montos [no son de nadie](#mi-parte-y-el-código).

## Del papel al pago

### El código QR llena la factura

Sirve la foto, el PDF o el XML. La app saca del QR de la DGII el RNC, el comprobante, la fecha y el monto. El ITBIS no viene en el código, así que lo calcula y pregunta.

<picture><source media="(max-width: 999px)" srcset="screenshots/escena-qr-movil.svg"><img src="screenshots/escena-qr.svg" width="100%" alt="A la izquierda, una factura electrónica en papel con su código QR enmarcado. A la derecha, la ficha que la app llenó: obra, proveedor, RNC, e-NCF, fecha, ITBIS y total, con el aviso de que salieron del QR de la DGII."></picture>

### Cobra tres viajes y llegaron dos

Cada factura se compara con la orden que la pidió y con los conduces que firmaron en la obra. Si cobra de más, la app lo dice antes de pagar.

<picture><source media="(max-width: 999px)" srcset="screenshots/escena-cruce-movil.svg"><img src="screenshots/escena-cruce.svg" width="100%" alt="La orden OC-0038 pidió 10 metros cúbicos de gravilla, hay dos conduces de 5 metros firmados y la factura cobra tres viajes. Debajo, el aviso de la app: cobra RD$24,750.00 y sus conduces suman RD$16,500.00."></picture>

### El pago sale en un solo PDF

Primero la relación con sus totales. Detrás, cada factura con su orden firmada y sus conduces. También baja en Excel, con fórmulas y filtros.

<picture><source media="(max-width: 999px)" srcset="screenshots/escena-pago-movil.svg"><img src="screenshots/escena-pago.svg" width="100%" alt="Cuatro hojas del mismo PDF, una detrás de otra: la relación del pago por RD$366,940.00 con sus totales por obra, la factura de la ferretería, la orden de compra firmada y sellada, y el conduce del camión."></picture>

### El dueño aprueba desde su teléfono

Si la empresa lo activa, ningún pago se marca como pagado sin su visto bueno. Lo que no cuadra lo devuelve con una nota, y queda escrito quién aprobó y qué día.

<picture><source media="(max-width: 999px)" srcset="screenshots/escena-dueno-movil.svg"><img src="screenshots/escena-dueno.svg" width="100%" alt="El teléfono del dueño. En el inicio, un pago esperando su aprobación. Al abrirlo, el total de RD$366,940.00 y dos botones: aprobar el pago o devolverlo con una nota."></picture>

### La lista se pasa en la obra

Tres marcas al día por obrero: la entrada, un pase sorpresa y la salida. Las tardanzas, los corridos y los medios días cuentan según las reglas de la empresa, y la quincena sale sumada.

<picture><source media="(max-width: 999px)" srcset="screenshots/escena-lista-movil.svg"><img src="screenshots/escena-lista.svg" width="100%" alt="La quincena de ocho obreros. Cada día lleva tres marcas: la entrada, el pase sorpresa y la salida. Al final de la fila, los días que cuentan y lo que se le paga a cada uno."></picture>

### Las obras se prestan material

Cuando el cemento de una obra termina en otra, el traslado queda anotado como una deuda entre las dos. Cada una lleva además su presupuesto contra lo gastado.

<picture><source media="(max-width: 999px)" srcset="screenshots/escena-obras-movil.svg"><img src="screenshots/escena-obras.svg" width="100%" alt="Tres obras con lo gastado contra su presupuesto y lo que tienen por pagar. Al lado, las cuentas entre ellas: Malta le debe RD$18,900.00 a Residencial EMMA, y Residencial EMMA le debe RD$16,800.00 a Capri 2."></picture>

### En la oficina, con tabla y teclado

La misma app en la computadora: filtros por obra, orden y fecha, y varias facturas marcadas a la vez para armar un pago. Se pone clara u oscura con el resto del sistema.

<picture><source media="(max-width: 999px)" srcset="screenshots/escena-oficina-movil.svg"><img src="screenshots/escena-oficina.svg" width="100%" alt="La misma app en la computadora, con el tema oscuro: las facturas pendientes en una tabla por obra, con su NCF, su estado, su orden y lo que le falta a cada una."></picture>

## Todo pasa en el aparato

Las facturas, las fotos y los documentos se guardan y se arman en el teléfono o en la computadora, con o sin internet. Lo de afuera se conecta solo si la empresa lo quiere.

<picture><source media="(max-width: 999px)" srcset="screenshots/escena-plano-movil.svg"><img src="screenshots/escena-plano.svg" width="100%" alt="Dentro de cada aparato viven la app, los datos, el lector de facturas y los documentos. Fuera, unidos con líneas de puntos porque son opcionales, están la nube del equipo, Claude y la verificación de la DGII."></picture>

## Decisiones técnicas

<details>
<summary><b>Lo que firma la DGII no lo toca la IA</b></summary>
<br>

El XML y el QR traen los datos tal como los declaró el proveedor. Claude solo entra cuando falta algo, y si un campo ya vino de la DGII, lo que diga la IA se descarta.

El coste es que las facturas viejas, sin QR, se escriben a mano o pasan por la IA y hay que revisarlas.
</details>

<details>
<summary><b>HTML y JavaScript, sin compilar</b></summary>
<br>

Se publica copiando los archivos. No hay dependencias que instalar ni una cadena de compilación que se quede vieja: las cuatro librerías que usa van dentro del proyecto.

El coste es un archivo principal de más de ocho mil líneas y ningún compilador que avise. Por eso las pruebas usan la app entera, como una persona.
</details>

<details>
<summary><b>El Excel se escribe byte a byte</b></summary>
<br>

Un `.xlsx` es un `.zip` con XML adentro. Un módulo propio de 150 líneas escribe los dos, con hojas, fórmulas, filtros y formato, y sirve también para los respaldos.

El coste es que solo sabe hacer lo que la app necesita. A cambio, funciona sin internet y no depende de una librería grande.
</details>

<details>
<summary><b>La app avisa, la persona decide</b></summary>
<br>

En una obra hay razones para casi todo: un flete aparte, un precio que subió, una orden que se hizo por teléfono. Los avisos nunca bloquean. Se responden con «Está bien» y esa respuesta queda guardada en la factura.

El coste es que un aviso se puede ignorar. Por eso cada pago dice, antes de presentarse, cuántas de sus facturas siguen con algo que revisar.
</details>

<details>
<summary><b>La nube llega después</b></summary>
<br>

Todo se escribe primero en IndexedDB. Si la empresa conecta su nube, en Supabase, cada aparato sube lo suyo y baja lo de los demás, con el registro cerrado y las fotos en una carpeta privada.

El coste son los choques: si dos aparatos cambian la misma factura, queda la última que llega.
</details>

## Calidad y límites

- 35 suites de Playwright recorren la app y abren lo que sale de ella: leen el texto de los PDF y calculan las fórmulas del Excel con LibreOffice.
- El RNC se revisa con su dígito verificador, y el comprobante con su tipo y su vencimiento.
- Está hecha para República Dominicana: NCF, RNC y factura electrónica de la DGII.
- Leer una factura en papel pide una clave de Claude. El QR, el XML y todo lo demás no la necesitan.
- Prepara y aprueba los pagos, pero no mueve dinero.

## Mi parte y el código

Soy su único desarrollador: las reglas de la DGII, la interfaz, los documentos y la nube. Esta página no lleva la dirección de la app para que los números de la empresa sigan siendo de la empresa; la puedo mostrar en una entrevista, con el código.

[Angelix Vásquez R.](https://github.com/AngelixVrobles), desarrollador full-stack en República Dominicana.
