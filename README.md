# SEGUNDO PROYECTO: MONITOREO DE ATLETAS
El Comité Olímpico Guatemalteco desea evolucionar su sistema de control de rendimiento de atletas hacia una herramienta más robusta e integral. Esta nueva versión deberá incorporar no solo el registro de entrenamientos, sino también la gestión financiera (planilla) y la administración de entrenamientos internacionales, con persistencia en archivos JSON/CSV y una base de datos relacional para garantizar mayor confiabilidad y escalabilidad.

<p align="center">
<img width="1949" height="1904" alt="Diagrama1" src="https://github.com/user-attachments/assets/2328f862-012c-462d-8967-11c5aef2fadf" />
</p>

```java
package Main;

import java.io.*;
import java.sql.*;
import java.util.*;
import com.google.gson.*;
import com.google.gson.reflect.TypeToken;

class Entrenamiento {
    String fecha, tipo, ubicacion, pais;
    double valor;
    Entrenamiento(String f,String t,double v,String u,String p){
        fecha=f;tipo=t;valor=v;ubicacion=u;pais=p;
    }
}

class Atleta {
    int id; // se usa en BD
    String nombre, disciplina, depto, nacionalidad, ingreso;
    int edad;
    List<Entrenamiento> entrenamientos=new ArrayList<>();
    Atleta(String n,int e,String d,String dep,String nac,String ing){
        nombre=n;edad=e;disciplina=d;depto=dep;nacionalidad=nac;ingreso=ing;
    }
    void agregar(Entrenamiento en){entrenamientos.add(en);}
    double promedio(){return entrenamientos.stream().mapToDouble(x->x.valor).average().orElse(0);}
    double mejor(){return entrenamientos.stream().mapToDouble(x->x.valor).max().orElse(0);}
    double pagoMensual(){
        double base=entrenamientos.size()*100;
        for(Entrenamiento en:entrenamientos){
            if(en.ubicacion.equalsIgnoreCase("internacional")) base+=50; // bonificación por extranjero
            if(en.valor>=mejor()) base+=20; // bonificación por superar mejor marca
        }
        return base;
    }
}

public class Main {
    static List<Atleta> atletas=new ArrayList<>();
    static Scanner sc=new Scanner(System.in);

    // === Configuración PostgreSQL ===
    private static final String URL = "jdbc:postgresql://localhost:5432/cogdb"; // Cambia "cogdb" si tu BD tiene otro nombre
    private static final String USER = "postgres";  // Usuario
    private static final String PASSWORD = "33016690"; // ⚠️ Coloca aquí tu contraseña real

    // Método centralizado para obtener conexión
    private static Connection getConnection() throws SQLException {
        return DriverManager.getConnection(URL, USER, PASSWORD);
    }

    public static void main(String[] args)throws Exception{
        while(true){
            System.out.println("\n--- Comité Olímpico GT ---");
            System.out.println("1.Nuevo atleta\n2.Nuevo entrenamiento\n3.Estadísticas\n4.Planilla\n5.Exportar CSV\n6.Guardar JSON\n7.Cargar JSON\n8.Guardar en BD\n9.Cargar desde BD\n10.Salir");
            String op=sc.nextLine();
            switch(op){
                case "1": registrarAtleta(); break;
                case "2": registrarEntrenamiento(); break;
                case "3": estadisticas(); break;
                case "4": planilla(); break;
                case "5": exportarCSV(); break;
                case "6": guardarJSON(); break;
                case "7": cargarJSON(); break;
                case "8": guardarBD(); break;
                case "9": cargarBD(); break;
                case "10": return;
            }
        }
    }

    static void registrarAtleta(){
        System.out.print("Nombre: "); String n=sc.nextLine();
        System.out.print("Edad: "); int e=Integer.parseInt(sc.nextLine());
        System.out.print("Disciplina: "); String d=sc.nextLine();
        System.out.print("Departamento: "); String dep=sc.nextLine();
        System.out.print("Nacionalidad: "); String nac=sc.nextLine();
        System.out.print("Fecha ingreso: "); String ing=sc.nextLine();
        atletas.add(new Atleta(n,e,d,dep,nac,ing));
    }
    static Atleta buscar(String n){return atletas.stream().filter(a->a.nombre.equalsIgnoreCase(n)).findFirst().orElse(null);}

    static void registrarEntrenamiento(){
        System.out.print("Atleta: "); Atleta a=buscar(sc.nextLine());
        if(a==null){System.out.println("⚠ No existe"); return;}
        System.out.print("Fecha: "); String f=sc.nextLine();
        System.out.print("Tipo: "); String t=sc.nextLine();
        System.out.print("Valor de rendimiento: "); double v=Double.parseDouble(sc.nextLine());
        System.out.print("Ubicación (nacional/internacional): "); String u=sc.nextLine();
        String p=u.equalsIgnoreCase("internacional")? sc.nextLine():"Guatemala";
        a.agregar(new Entrenamiento(f,t,v,u,p));
    }

    static void estadisticas(){
        System.out.print("Atleta: "); Atleta a=buscar(sc.nextLine());
        if(a==null){System.out.println("⚠ No existe"); return;}
        System.out.println("Promedio: "+a.promedio());
        System.out.println("Mejor: "+a.mejor());

        // Evolución en el tiempo
        System.out.println("\n📈 Evolución en el tiempo (ordenado por fecha):");
        a.entrenamientos.stream().sorted(Comparator.comparing(e->e.fecha))
                .forEach(en->System.out.println(en.fecha+" "+en.tipo+" "+en.valor+" ("+en.ubicacion+")"));

        // Comparar nacional vs internacional
        double promNac=a.entrenamientos.stream().filter(en->en.ubicacion.equalsIgnoreCase("nacional")).mapToDouble(en->en.valor).average().orElse(0);
        double promInt=a.entrenamientos.stream().filter(en->en.ubicacion.equalsIgnoreCase("internacional")).mapToDouble(en->en.valor).average().orElse(0);
        System.out.println("Promedio Nacional: "+promNac+" | Promedio Internacional: "+promInt);
    }

    static void planilla(){
        for(Atleta a:atletas){
            System.out.println("\n--- Planilla de "+a.nombre+" ---");
            System.out.println("Salario base: Q"+(a.entrenamientos.size()*100));
            long ext=a.entrenamientos.stream().filter(en->en.ubicacion.equalsIgnoreCase("internacional")).count();
            System.out.println("Bonificación por entrenamientos en el extranjero: Q"+(ext*50));
            long mej=a.entrenamientos.stream().filter(en->en.valor>=a.mejor()).count();
            System.out.println("Bonificación por superar mejor marca: Q"+(mej*20));
            System.out.println("Total: Q"+a.pagoMensual());
            System.out.println("Número de entrenamientos registrados: "+a.entrenamientos.size());
        }
    }

    static void exportarCSV(){
        try(PrintWriter pw=new PrintWriter("reporte.csv")){
            pw.println("Nombre,Disciplina,Promedio,Mejor,Salario");
            for(Atleta a:atletas)
                pw.println(a.nombre+","+a.disciplina+","+a.promedio()+","+a.mejor()+","+a.pagoMensual());
        }catch(Exception e){System.out.println("Error CSV: "+e.getMessage());}
    }
    static void guardarJSON(){
        try(PrintWriter pw=new PrintWriter("datos.json")){
            pw.print(new Gson().toJson(atletas));
        }catch(Exception e){System.out.println("Error JSON: "+e.getMessage());}
    }
    static void cargarJSON(){
        try(BufferedReader br=new BufferedReader(new FileReader("datos.json"))){
            atletas=new Gson().fromJson(br,new TypeToken<List<Atleta>>(){}.getType());
        }catch(Exception e){System.out.println("Error cargar: "+e.getMessage());}
    }

    // === BD ===
    static void guardarBD(){
        try(Connection c=getConnection()){
            PreparedStatement psA=c.prepareStatement("INSERT INTO atletas(nombre,edad,disciplina,depto,nacionalidad,ingreso) VALUES(?,?,?,?,?,?)",Statement.RETURN_GENERATED_KEYS);
            PreparedStatement psE=c.prepareStatement("INSERT INTO entrenamientos(atleta_id,fecha,tipo,valor,ubicacion,pais) VALUES(?,?,?,?,?,?)");
            for(Atleta a:atletas){
                psA.setString(1,a.nombre); psA.setInt(2,a.edad); psA.setString(3,a.disciplina);
                psA.setString(4,a.depto); psA.setString(5,a.nacionalidad); psA.setString(6,a.ingreso);
                psA.executeUpdate();
                ResultSet rs=psA.getGeneratedKeys(); if(rs.next()) a.id=rs.getInt(1);
                for(Entrenamiento en:a.entrenamientos){
                    psE.setInt(1,a.id); psE.setString(2,en.fecha); psE.setString(3,en.tipo);
                    psE.setDouble(4,en.valor); psE.setString(5,en.ubicacion); psE.setString(6,en.pais);
                    psE.executeUpdate();
                }
            }
            System.out.println("✅ Datos guardados en BD (PostgreSQL)");
        }catch(Exception e){System.out.println("❌ Error al guardar en BD: "+e.getMessage());}
    }

    static void cargarBD(){
        atletas.clear();
        try(Connection c=getConnection()){
            Statement st=c.createStatement();
            ResultSet rs=st.executeQuery("SELECT * FROM atletas");
            while(rs.next()){
                Atleta a=new Atleta(rs.getString("nombre"),rs.getInt("edad"),rs.getString("disciplina"),
                        rs.getString("depto"),rs.getString("nacionalidad"),rs.getString("ingreso"));
                a.id=rs.getInt("id");
                atletas.add(a);
            }
            PreparedStatement ps=c.prepareStatement("SELECT * FROM entrenamientos WHERE atleta_id=?");
            for(Atleta a:atletas){
                ps.setInt(1,a.id);
                ResultSet re=ps.executeQuery();
                while(re.next()){
                    a.agregar(new Entrenamiento(re.getString("fecha"),re.getString("tipo"),re.getDouble("valor"),
                            re.getString("ubicacion"),re.getString("pais")));
                }
            }
            System.out.println("✅ Datos cargados desde BD (PostgreSQL)");
        }catch(Exception e){System.out.println("❌ Error al cargar desde BD: "+e.getMessage());}
    }
}
