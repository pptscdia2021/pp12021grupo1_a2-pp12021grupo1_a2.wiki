El sistema permite obtener información de los mercados financieros, las pruebas actuales se realizan sobre la bolsa y acciones que cotizan en la bolsa de Madrid.

Recomendamos realizar las siguientes instalaciones de paquetes para la extracción de datos del portal de la bolsa de Madrid.
pip install requests
pip install beautifulsoup
pip install lxml
pip install pandas
pip install matplotlib


clase Accion
    # origen es el origen de los datos - ex: investpy_spain,investpy_usa,bolsa_madrid
    # nombre es el nombre de la accion para el origen dado
    # valor es el valor de la accion
    # volumen es el volumen de las acciones
    # variacion es la variacion de las acciones con respecto al dia anterior (en caso de ser habil)
    # fecha es la fecha a la cual corresponden los valores anteriores obtenidos

   
   Metodos:
    __init__(self,origen,nombre=None,valor=None,volumen=None,variacion=None,fecha=None)
    El método constructor de la clase requiere el origen para poder crear la instancia, todos los otros parámetros son opcionales y en función a cada uno de ellos es que se podrá obtener determinada respuesta en cada metodo    
       
   __guardar__(self)
    El método guarda el registro de la accion en un csv, el mismo tendrá el nombre asociado según el origen de la instancia de la clase, en caso de que dicho archivo ya exista va a agregar la información nueva al mismo archivo. Es necesario para el uso del método que la instancia tenga declarada todos los paramentros que la definen, es decir valor,volumen,variación,nombre,y fecha. Si alguno de estos valores no esta declarado entonces devolverá el siguiente mensaje de error
        "EL METODO __guardar__ requiere que se carguen todos los argumentos"
   
__leer__(self)
        '''Lee el registro de la accion de un csv'''
       El método requiere que se defina un origen y para evitar que se lo declare en blanco o “ ” lo valida con la sentencia    
               if self.origen == "" and self.nombre == None and self.fecha == None 
En caso contrario dara el siguiente mensaje de error
                "EL METODO __leer__ requiere que se carguen los arguentos ORIGEN,NOMBRE,FECHA"
Luego dependiendo de que parámetros se cargaron es la información que devolvera                
En el caso de que no se declare el nombre ni la fecha            
elif self.nombre == None and self.fecha == None
Creamos un dataframe a partir del archivo csv asociado al origen indicado en la instancia.
                array_acciones= pd.read_csv('bolsa_'+str(self.origen)+'.csv',names=["Nombre", "Valor", "Variacion", "Volumen", "Fecha"])
A dicho dataframe aplicamos filtros por nombre y por fecha indicando que no pueden ser campos sin información (“ ”) al resultado de ese dataframe filtrado lo asignamos nuevamente al df recientemente generado y devolvemos el resultado.
                lista_acciones=array_acciones.loc[(array_acciones['Nombre'] != "") & (array_acciones['Fecha'] != "")]
En caso de que fecha fuese un parámetro sin declarar aplicaremos el filtro únicamente en el nombre, es decir que buscaremos dentro del df la información que contenga en la columna Nombre los datos del parámetro nombre en la instancia que ejecuta el metodo           
            elif  self.fecha == None:
                array_acciones= pd.read_csv('bolsa_'+str(self.origen)+'.csv',names=["Nombre", "Valor", "Variacion", "Volumen", "Fecha"])
                lista_acciones=array_acciones.loc[(array_acciones['Nombre'] == self.nombre) & (array_acciones['Fecha'] != "")]
           
En el caso de que sea el nombre el parámetro que no esta declarado el filtro aplicado será para todos los valores con una determinada fecha
           elif  self.nombre == None:
                array_acciones= pd.read_csv('bolsa_'+str(self.origen)+'.csv',names=["Nombre", "Valor", "Variacion", "Volumen", "Fecha"])
                lista_acciones=array_acciones.loc[(array_acciones['Nombre'] != "") & (array_acciones['Fecha'] == self.fecha)]
             
Por ultimo se contempla el caso que tengamos la fecha y el nombre definido en la instancia, en ese caso se buscaran las coincidencias de ambos parametros
            else  :
                array_acciones= pd.read_csv('bolsa_'+str(self.origen)+'.csv',names=["Nombre", "Valor", "Variacion", "Volumen", "Fecha"])
                lista_acciones=array_acciones.loc[(array_acciones['Nombre'] == self.nombre) & (array_acciones['Fecha'] == self.fecha)]
                
En el caso de que no exista un archivo CSV asociado al nombre de origen que tiene definida la instancia debería devolver un error de FileNotFoundError, el mismo lo capturamos para poder devolver un error mas sencillo de comprender               
        except FileNotFoundError:
            print("EL ARCHIVO DE ORIGEN NO EXISTE")
   
   __imprimir__(self)
        '''Imprime la informacion del objeto'''
El método imprimir busca una forma prolija de mostrar la información que tiene declarada la instancia de la clase.   
    
    __historico__(self,fecha_inicio)
        '''Retorna los valores históricos de la accion'''
El método histórico permite obtener todos los registros que tengamos almacenados en CSV para determinado Origen y con un nombre de acción determinada desde una fecha determinada, a misma debe ser pasada como argumento del metodo, en caso de que no se declaren alguno de los dos parámetros indicara un error    
    if self.origen == "" or self.nombre == None  :
            "EL METODO __historico__ requiere que se carguen los arguentos ORIGEN y NOMBRE"
            
            lista_acciones=array_acciones.loc[(array_acciones['Nombre'] == self.nombre) & (array_acciones['Fecha'] >= fecha_inicio)]
               

   __maximo__(self)
        '''Retorna la accion con mayor ganancia'''
El método máximo compara el parámetro de variación en todas las entradas de una determinada fecha y origen, es por eso que se aplica un control para ver que este definida la fecha y el origen de la instancia
        if self.origen == "" or self.fecha == None  :
            "EL METODO __maximo__ requiere que se carguen los arguentos ORIGEN y FECHA"
           Para esto generamos un df con las filas que contengan en la columna Fecha el valor que tiene declarada en la instancia como fecha 
            lista_acciones=array_acciones.loc[(array_acciones['Fecha'] == self.fecha)]
            
      Luego buscaremos la acción cuya variación sea la mas alta y traeremos toda la información de dicha fila
                maxima =  lista_acciones.loc[lista_acciones["Variacion"].idxmax()]
     Se considera que puede dar un error ValueError en el caso de que para la fecha solicitada en el registro CSV no exista ninguna entrada, para esto capturamos la excepción 
       except ValueError:
                print("SIN REGISTROS PARA LA FECHA")
           
   __minimo__(self)
        '''Retorna la accion con mayor perdida'''
       Funciona de la misma manera que el máximo pero buscando el índice con mayor perdida 
        
   
__graficar__(self,tipo)
El metodo graficar permite obtener un grafico del histórico de la acción cuyo nombre este definido en la instancia. Para esto usamos la librería matplotlib. 
        import matplotlib.pyplot as plt
        lista_acciones=array_acciones.loc[(array_acciones['Nombre'] == self.nombre)]
  El método graficar requiere el argumento tipo el cual nos pregunta que parámetro queremos que grafique, eso puede ser la Variacion,Valor,Volumen de la acción.
        if tipo == "Variacion":
            plt.plot(lista_acciones['Fecha'],lista_acciones['Variacion'])
        elif tipo == "Valor":
            plt.plot(lista_acciones['Fecha'],lista_acciones['Valor'])
        elif tipo == "Volumen":
            plt.plot(lista_acciones['Fecha'],lista_acciones['Volumen'])
        
	Ante la posibilidad de cometer un error en el tipeo o no conocer los argumentos validos el siguiente mensaje será generado
else:
            print("ENTRADA NO VALIDA - SELECCION (Variacion) - (Volumen) - (Valor) ")	


FUNCIONES ADICIONALES PARA EXTRAER INFORMACION DE LA BOLSA

generar_tabla(url,tipo,att_nom,att_val)
    '''Se genera un arreglo de informacion (tabla) a partir de la informacion obtenida dentro de la etiqueta de tipo (tipo) identificada con los atributos (att_nom) y (att_val) dentro de la (url) '''    
Utilizamos la librería requests para obtener el html de la pagina cargada como url, luego convertimos el código html mediante la librería beautifulsoup en un objeto de dicha librería, aplicamos el método find con los datos pasados como parámetro de atributo y valor de atrubuto para encontrar la tabla donde esta la información requerida
    page = requests.get(url).text
    soup = BeautifulSoup(page, "lxml")
    tabla = soup.find(tipo, attrs={att_nom: att_val})
    tabla
    return tabla



limpiar_tabla(tabla,nombre,precio,cambio_porc,volumen)
    '''La funcion genera un archivo csv con la fecha de ejecucion y una copia del mismo con un nombre generico a partir de la tabla obtenida en la funcion generar_tabla. Nombre corresponde a el numero de celda donde esta el nombre identificador de la accion. Precio corresponde al valor de la accion al momento de la consulta, cambio_porc es la variacion porcentual con el ultimo cierre, volumen es la cantidad de acciones        '''
Inicializamos los valores de las variables
    origen="pag_yahoo"  
    name=""
    price=""
    cambio=""
    volumen_num=""
Obtenemos de la libreria datetime el registro de la fecha
    time_stamp=datetime.now()
    time_stamp.strftime("%Y%m%d%H")
   
    nroFila=0
 Creamos una lista vacia para poder llenar a posterior 
   acciones=[]
      
 Por cada fila que figura en la tabla que devolvio la funcion anterior vamos a buscar cada tag tr que es una fila en la tabla html, luego vamos a buscar por cada fila todas las tag td que son las columnas, asi tenemos posibilidad de acceder a toda la información de la tabla celda por celda.  
    for fila in tabla.find_all("tr"):
        nroCelda=0
        for celda in fila.find_all('td'):
Evaluamos si la columna de la celda donde estamos coincide con cada una de las posiciones que tenemos ya analizadas, es decir nombre es columna 1 , precio columna 2, etc.
Cuando nuestro puntero este en dicha columna obtendremos el texto de dicha celda  
           if nroCelda==nombre:
                name=celda.text
                print("Indice:", name)
            if nroCelda==precio:
                price=celda.text
Debido al formato de la pagina que tenemos como requerimiento eliminamos los . y las , las convertimos en puntos
** Para una implementación posterior se puede encerrar este código dentro de una validación donde si el valor retornado no es un int o un float se ejecute la conversión y de lo contrario se mantenga los valores por igual, esto debido a que si se elige otra pagina para hacer el web scrapping podría ser que los decimales y separadores de mil estén en otro formato.**
                price=price.replace(".","")
                price=price.replace(",",".")
                print("Valor:", price)
            if nroCelda==cambio_porc:
                cambio=celda.text
                cambio=cambio.replace(".","")
                cambio=cambio.replace(",",".")

                print("Variacion %:", cambio)
            if nroCelda==volumen:
                volumen_num=celda.text
                volumen_num=volumen_num.replace(".","")
                volumen_num=volumen_num.replace(",",".")          
                print("Volumen:", volumen_num)
            nroCelda=nroCelda+1
        nroFila=nroFila+1
Luego de obtener toda la información necesaria generamos un objeto de tipo Accion con todos los datos obtenidos
        accion=Accion(origen,name,precio,volumen_num,cambio,time_stamp.strftime('%d/%m/%Y'))
Cada objeto se agrega en la lista que creamos de manera de devolver una lista de objetos        
       acciones.append(accion)
    return acciones


devolver_inverstpy(accion,fecha,pais)
    '''Se obtiene un dataframe con la información entregada por la api INVESTPY con datos de la accion consultada en la fecha y el pais de interes'''
   Definimos el rango de fechas HOY y AYER para poder definir en la api que queremos que nos devuelva los datos de hoy
   
    fecha_datetime=datetime.strptime(fecha, '%d/%m/%Y')
    yesterday = fecha_datetime - timedelta(days=1)
    ayer=yesterday.strftime('%d/%m/%Y')
    
El motodo quotes de investpy  devuelve un objeto con datos de la acción solicitada en el país indicado     
    search_result= investpy.search_quotes(text=accion,products=['stocks'],countries=[pais],n_results=1)
Con el objeto creado usamos el metodo retrieve_historical_data indicamos el rango de fechas que queremos obtener la informacion de las acciones. **Este metodo se podria reutilizar en el caso de querer obtener un historico mas amplio de valores de accion o crear por unica vez  una tabla historica para tener como referencia para futuros analisis.**
        historical_data = search_result.retrieve_historical_data(from_date=ayer, to_date=fecha)
Nos encontramos algunos casos que devolvía mas de una fila para la misma consulta, por lo cual le indicamos que solo buscamos el primer valor devuelto       
 valor= historical_data.head()
Durante las pruebas vimos que si la consulta la realizamos un dia feriado o no laborable no teniamos respuesta, esto es debido a que devuelve valores solamente si la bolsa abrio en el rango de ayer y hoy, asumimos que esto sucede ya que como trabaja con valores historicos si la fecha actual o la inmediatamente anterior no tiene valores de referencia no puede calcular la variación y devuelve error, para estos casos capturamos el error y notificamos que la bolsa no ha abierto  
  except :
        valor="NO ABRIO LA BOLSA"
Por ultimo devolvemos el par de datos valor y acción , esto es debido a que el nombre de la acción no es un dato que devuelva el método historico    
 return valor,accion


listado_acciones(pais,fecha)
    '''Obtiene a partir de la API investpy la lista de acciones disponibles para un determinado (pais) en una determinada (fecha). A partir de esta lista vamos a llamar a la funcion devolver_investpy. Los resultados los guardara en un csv con la fecha y una copia con un nombre generico'''
Inicializamos las siguientes variables para trabajar
    origen="investpy_"+pais
El metodo stocks.get_stocks_dict Devuelve una lista de las acciones, en forma de diccionario, disponibles e información asociada a las mismas un ejemplo del retorno es
{'country': 'spain', 'name': 'ACS', 'full_name': 'ACS Actividades de Construccion y Servicios SA', 'isin': 'ES0167050915', 'currency': 'EUR', 'symbol': 'ACS'}

**Este método podría reutilizarse si a futuro necesitaramos obtener información adicional como el nombre completo o si se cambiara el país de origen tendríamos acceso a la divisa en la cual cotiza para generar la correspondiente conversión de ser necesario.**
   
   diccionario=investpy.stocks.get_stocks_dict(country=pais,columns=None,as_json=False)
    acciones_pais=[]
    acciones=[]
Del diccionario obtenido solo vamos a utilizar el nombre de la acción por lo cual llenamos la lista acciones_pais con los nombres de las acciones
    for nombre in diccionario:
        acciones_pais.append(nombre["name"])
Ya teniendo una lista de las acciones que estuvieron disponibles en el periodo buscado podemos hacer las llamadas a la función devolver_inverstpy
        try:
            valor,accion=devolver_inverstpy(nombre["name"],fecha,pais)
La función puede devolver como datos NO HAY REGISTROS cuando dicha acción no cotizo en bolsa, o puede devolver un dataframe con dichos datos, como solo nos interesa obtener los datos del dataframe evaluamos si valor es un string o un dataframe        
         if isinstance(valor,str):
                pass
            else:
Si el valor es un dataframe convertimos el mismo en una lista con el metodo tolist() de pandas.
A dicha lista le agregamos en la primer posición el nombre de la acción que no era devuelta por el dataframe
                lista_valores=valor.values.tolist()
                lista_valores[0].insert(0,accion)
                print(lista_valores[0])
            print("LOS ARGUMENTOS SON:")
            print(origen,lista_valores[0][0], lista_valores[0][1],lista_valores[0][5],lista_valores[0][6], fecha)
 Creamos un objeto acción con los valores obtenidos           
          accion=Accion(origen,lista_valores[0][0], lista_valores[0][1],lista_valores[0][5],lista_valores[0][6], fecha)
            acciones.append(accion)    
       
           
   
evaluar_diferencias(cv_madrid,csv_investpy,fecha)
    '''La funcion toma dos archivos CSV de distintas fuentes y compara las variaciones entre ambas fuentes comparando según el nombre para determinada fecha'''
    import pandas as pd
    relacion_acciones= dict()
El diccionario se armo para poder tener una relación uno a uno entre los símbolos utilizados por investpy y los que están en la bolsa de Madrid.
    relacion_acciones= {'ACCIONA' : 'Acciona' , 'ACERINOX' : 'Acerinox' , 'ACS' : 'ACS' , 'AENA' : 'Aena' , 'ALMIRALL' : 'Almirall' , 'AMADEUS' : 'Amadeus' , 'ARCELORMIT.' : 'ArcelorMittal' , 'B.SANTANDER' : 'Santander' , 'BA.SABADELL' : 'B. Sabadell' , 'BANKINTER' : 'Bankinter' , 'BBVA' : 'BBVA' , 'CAIXABANK' : 'Caixabank' , 'CELLNEX' : 'Cellnex Telecom' , 'CIE AUTOMOT.' : 'Cie Automotive' , 'ENAGAS' : 'Enagas' , 'ENDESA' : 'Endesa' , 'FERROVIAL' : 'Ferrovial' , 'FLUIDRA' : 'Fluidra' , 'GRIFOLS CL.A' : 'Grifols' , 'IAG' : 'IAG' , 'IBERDROLA' : 'Iberdrola' , 'INDITEX' : 'Inditex' , 'INDRA A' : 'Indra A' , 'INM.COLONIAL' : 'Inmobiliaria Colonial' , 'MAPFRE' : 'Mapfre' , 'MELIA HOTELS' : 'Melia Hotels' , 'MERLIN' : 'Merlin Properties SA' , 'NATURGY' : 'Naturgy Energy' , 'PHARMA MAR' : 'Pharma Mar' , 'REPSOL' : 'Repsol' , 'SOLARIA' : 'Solaria' , 'TELEFONICA' : 'Telefonica' , 'VISCOFAN' : 'Viscofan' }

Creamos dos dataframe donde cada uno se corresponde a un archivo csv con un origen distinto,a cada uno le asignamos los nombres de columna  
    df = pd.read_csv(cv_madrid,names=["Nombre", "Valor", "Variacion", "Volumen", "Fecha"])
    df2 = pd.read_csv(csv_investpy,names=["Nombre", "Valor", "Variacion", "Volumen", "Fecha"])

    Creamos nuevos dataframe a partir del filtro por fecha del que ya teníamos generado, posteriormente convertimos en listas a los mismos
    df = df[(df['Fecha'] == fecha)]
    df2 = df2[(df2['Fecha'] == fecha)]
    df = df.values.tolist()
    df2 = df2.values.tolist()
Contrastamos contra cada accion del origen1 si encuentra el mismo simbolo (nombre) de acción en el origen2 usando el diccionario ya definido como mecanismo para asegurar que los caracteres y nombres se correspondan entre ambos origenes   
 for N in df:
        nombre=N[0]
        val1=N[1]
        var1=N[2]
        vol1=N[3]
        for M in df2:
            try:
      En el caso de que se encuentre una correlacion tomamos los valores del origen2 y los imprimimos en pantalla comparándolos con los hallados en el origen1 
                if M[0]==relacion_acciones[nombre]:
                    
                    nuevo_nombre=relacion_acciones[nombre]
                    val2=M[1]
                    var2=M[2]
                    vol2=M[3]
                    difval=float(val2)-float(val1)
                    difvar=abs(float(var2))-abs(float(var1))
                    difvol=float(vol2)-float(vol1)
           
Como puede darse el caso que el nombre del origen1 no este declarado en el diccionario (es cuando no se registro previamente dicha acción en el origen2 y por ende no pudimos cargar o tener referencia del nombre en el origen2)  capturamos la excepción y saltamos el ciclo.
 except KeyError:
                pass
   
        print("NOMBRE1:"+str(nombre)+" NOMBRE2: "+str(nuevo_nombre)+" VAL1: "+str(val1)+" VAL2: "+str(val2)+" VAR1: "+str(var1)+" VAR2: "+str(var2)+" VOL1: "+str(vol1)+" VOL2: "+str(vol2))
        
        print("NOMBRE1:"+str(nombre)+" DIFERENCIA DE VALOR: "+str(difval)+" DIFERENCIA DE VARIACION: "+str(difvar)+" DIFERENCIA DE VOLUMEN: "+str(difvol))




