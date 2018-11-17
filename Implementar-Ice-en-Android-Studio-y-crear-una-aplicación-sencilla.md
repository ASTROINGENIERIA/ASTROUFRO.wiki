## Requisitos
* Software Ice instalado
* Nuevo proyecto en android studio (basic activity)
* Api mayor o igual a 24 (android 7.0 o mayor)
## Configurar Gradle
Dirigirse a _File->Project Structure_. Una vez dentro dirigirse a _app_ ubicada en _Modules_ y luego en _Dependencies_, clic en _add->Library dependency_, y buscar "com.zeroc:ice:3.7.1-1".
## Crear archivo slice y generar las _stubs_
Añadir un nuevo _package_ (dentro del directorio _java_) y nombrarlo como "slice". Le añadimos un nuevo _File_ y escribimos lo siguiente:

    // Printer.ice
    module Demo
    {
        interface Printer
        {
            // A client can invoke this operation on a server.
            // In this example we print the string s
            void printString(string s);
        }
    }

Luego, generamos los archivos con el comando _slice2java_. Para esto, hacer clic derecho sobre el archivo, y después en _Open in terminal_ y escribir el comando.
## Modificar clase _MainActivity_
Para empezar, creamos un nuevo boton que nos servirá para ejecutar un "Hola Mundo" cada vez que se le haga clic. Luego, agregamos la función que nos permitirá ejecutar un "Hola Mundo" en el servidor (Ingrese el n° ip del servidor donde se indica). Para ésto último, creamos una subclase (dentro de _MainActivity_) que herede de AsyncTask (muy importante!).
Finalmente nos debería quedar algo parecido a lo siguiente:

    //Clase MainActivity
    public class MainActivity extends AppCompatActivity implements View.OnClickListener {
        Button btn;
        @Override
        protected void onCreate(Bundle savedInstanceState) {
            super.onCreate(savedInstanceState);
            setContentView(R.layout.activity_main);
            btn=findViewById(R.id.id_btn);
            btn.setOnClickListener(this);
    
        }
    
        @Override
        public void onClick(View v) {
            if (v.getId()==R.id.id_btn){
                InternetAsyncTask iat=new InternetAsyncTask();
                iat.execute();
            }
        }
    
        class InternetAsyncTask extends AsyncTask<Void,Void,Void>{
    
            @Override
            protected Void doInBackground(Void... voids) {
                try (Communicator communicator = Util.initialize()) {
                    ObjectPrx base = communicator.stringToProxy("SimplePrinter:default -h IngreseIPServidorAqui -p 10000"); //Consulte el numero ip del servidor
                    PrinterPrx printer = PrinterPrx.checkedCast(base);
                    if (printer == null) {
                        throw new Error("Invalid proxy");
                    }
                    printer.printString("Hello World");
                }
                return null;
            }
        }
    }

Para implementar el botón dentro del diseño de vista, nos debemos dirigir a _java->res->layout->activity_main.xml_ y modificar _TextLayout_ por _Button_ y agregarle un _id_, quedando algo parecido a esto:

    //Layout activity_main.xml
    <?xml version="1.0" encoding="utf-8"?>
    <android.support.constraint.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
        xmlns:app="http://schemas.android.com/apk/res-auto"
        xmlns:tools="http://schemas.android.com/tools"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        tools:context=".MainActivity">
    
        <Button
            android:id="@+id/id_btn"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Hello World!"
            app:layout_constraintBottom_toBottomOf="parent"
            app:layout_constraintLeft_toLeftOf="parent"
            app:layout_constraintRight_toRightOf="parent"
            app:layout_constraintTop_toTopOf="parent" />
    
    </android.support.constraint.ConstraintLayout>

Finalmente, le damos permisos de Internet a la aplicación en _manifests->AndroidManifest.xml_. Para esto, añadimos los siguiente:

    <uses-permission android:name="android.permission.INTERNET"/>

## Ejecutar la app
Arranque el servidor y ejecute la aplicación con un emulador o dispositivo con versión de android mayor o igual a 7.0