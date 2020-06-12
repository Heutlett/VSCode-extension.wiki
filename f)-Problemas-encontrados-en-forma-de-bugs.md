## Problema al intentar mostrar datos en el html del webview en la extensión de VSCode
Al intentar mostrar los datos de los punteros en la tabla del html de la extensión en VSCode no lograba obtener los datos, y esto se debía a que no conocía el funcionamiento de los template strings, para solucionarlo investigué al respecto e implementé una función que generaba el script en un string y este se lo concatenaba al template string que usaba el html.

Una vista previa de esto:

`function generateTable(){

	var texto = `var tb1 = document.getElementById("t01"); `;

	for (var i=0; i< listaGlobal.length; i++){

		texto = texto + 

		`
		var row = tb1.insertRow();
		var cell1 = row.insertCell();
		var cell2 = row.insertCell();
		var cell3 = row.insertCell();
		var cell4 = row.insertCell();
		var cell5 = row.insertCell();
		var cell6 = row.insertCell();
		cell1.innerHTML = ` + listaGlobal[i][0] + `;
		cell2.innerHTML = ` + listaGlobal[i][1] + `;
		cell3.innerHTML = ` + listaGlobal[i][2] + `;
		cell4.innerHTML = ` + listaGlobal[i][3] + `;
		cell5.innerHTML = ` + listaGlobal[i][4] + `;
		cell6.innerHTML = ` + listaGlobal[i][5] + `;
		`
	}
	return texto;
}`

## Doble garbage collector en el servidor a pesar de ser Singleton
A pesar de que el garbage collector se implementó como un singleton a la hora de realizar ciertas funciones con los punteros que se encontraban en el servidor sucedía que parecía que habían dos instancias de garbage collector y esto generaba un bug que hacia que se mostrará en la tabla distintos punteros separados por un intervalo de tiempo, (parpadeaba). Este problema se debía a que se estaba cerrando el socket cada vez que se terminaba la ejecución de un request en el server. La solución fue dejar el socket abierto.