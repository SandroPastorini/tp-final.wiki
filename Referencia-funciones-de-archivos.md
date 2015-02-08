Assign:
Asigna un nombre a un archivo.
Procedure Assign(
	out f:file;
	const nombre: string
);

Close:
Escribe el buffer al archivo y lo cierra.
Procedure Close(
	var f:file
);
Eof:
Verifica que el puntero haya llegado al final del archivo. Devuelve true si se cumple. Si no se especifica un archivo, se asume la entrada estándar.

Function EOF(
	var f:file
):Boolean;

Filsize:
Devuelve el número total de registros en el archivo F. Si F es un archivo vacío, Filesize devuelve 0.

Function FileSize(
	var f: file
):Int64;

IOResult:
Contiene el resultado de cualquier llamada a una operación de  entrada/salida cuando la directiva del compilador {$i-} está activa, deshabilitando el chequeo E/S. Cuando se lee una bandera, esta se resetea a cero.
Si IOResult es cero, la operación se completó exitosamente; de lo contrario ha ocurrido un error.

Function IOResult: Word;

Read:
Lee uno o más valores de un archivo F y los deposita en las variables V1, V2, etc. Si no se especifica un archivo, se asume la entrada estándar.

Procedure Read(
	Args: Arguments
);

Reset:
Abre una archivo F para su lectura. Si F es un archivo de texto, o refiere a la E/S estándar, entonces es abierto en modo de sólo lectura. De lo contrario, es abierto con el modo especificado en filemode.

Procedure Reset(`
	`var f:File`
`);



Rewrite:
Abre un archivo F para su escritura. Si F es un archivo con o sin tipo, se lo abre para lectura y escritura. Si Rewrite encuentra un archvo con el mismo nombre que F, éste es truncado a un largo 0. Si no lo encuentra, crea un archivo nuevo.

procedure Rewrite(
  var f: file;
  l: LongInt
);

procedure Rewrite(
  var f: file
);

procedure Rewrite(
  var f: TypedFile
);

procedure Rewrite(
  var t: Text
);

Seek:
Posiciona el puntero del archivo f al registro número pos. El primer registro en un archivo tiene índice 0.

procedure Seek(
  var f: file;
  Pos: Int64
);

Write:
Escribe contenidos desde las variables V1, V2, etc. en el archivo F. Si F tiene tipo, las variables V1, V2, etc. deben tener el mismo tipo que la declaración del tipo de F. No se permiten los archivos sin tipo.
Si se omite el parámetro F, se asume la sálida estándar.

procedure Write(
  Args: Arguments
);

procedure Write(
  var F: Text;
  Args: Arguments
);