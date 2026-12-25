# Project method call graph

Diagram ini mencakup method yang didefinisikan di source code solution (`beautify` dan `theTester`) dan dipanggil melalui alur aplikasi atau test. Method dari .NET, NuGet, dan framework test tidak dicantumkan. Constructor dipisahkan dari daftar method; constructor dependency injection dicatat tersendiri di bawah.

## Call graph — method project

```mermaid
flowchart TD
    subgraph TestProject["theTester — dipanggil test runner"]
        T1["Test1.TestMethod1() — public"]
        T2["Test1.TestMethod2() — public"]
        T3["Test1.TestMethod3() — public"]
        T4["Test1.TestMethod4() — public"]
        T5["Test1.TestMethod5() — public"]
    end

    subgraph App["beautify — method project"]
        Main["Program.Main(args) — public static"]
        JExec["jsonProcess.execute() — internal"]
        JProps["jsonProcess.getProperties() — internal"]
        Proj["projectionService.getProjections() — internal"]
        Wrap["wrapper.execute(awal, akhir) — internal"]
        Table["asTable.execute() — internal"]
        Spread["spreader.execute() — internal"]
    end

    T1 -->|memanggil| Main
    T2 -->|memanggil| Main
    T3 -->|memanggil| Main
    T4 -->|memanggil| Main
    T5 -->|memanggil| Main

    Main -->|cabang JSON| JExec
    Main -->|cabang format projection| Proj
    Main -->|cabang wrap| Wrap
    Main -->|cabang table| Table
    Main -->|cabang spread| Spread

    Proj -->|mengambil nilai property| JProps
    Wrap -->|memproses projection bila tersedia| Proj
```

## Daftar method yang tercakup

| Method | Akses | Dipanggil dari |
|---|---|---|
| `Program.Main(string[] args)` | `public static` | Entry point aplikasi; juga dari lima method test |
| `jsonProcess.execute()` | `internal` | Cabang JSON di `Program.Main` |
| `jsonProcess.getProperties()` | `internal` | `projectionService.getProjections()` |
| `projectionService.getProjections()` | `internal` | `Program.Main` dan `wrapper.execute()` |
| `wrapper.execute(string awal, string akhir)` | `internal` | Cabang wrap di `Program.Main` |
| `asTable.execute()` | `internal` | Cabang table di `Program.Main` |
| `spreader.execute()` | `internal` | Cabang spread di `Program.Main` |
| `Test1.TestMethod1()` | `public` | Test runner MSTest |
| `Test1.TestMethod2()` | `public` | Test runner MSTest |
| `Test1.TestMethod3()` | `public` | Test runner MSTest |
| `Test1.TestMethod4()` | `public` | Test runner MSTest |
| `Test1.TestMethod5()` | `public` | Test runner MSTest |

Tidak ada method `private` yang dideklarasikan secara eksplisit di source code saat diagram ini dibuat. Semua 12 method yang terdaftar memiliki pemanggil: test runner atau method project lain/cabang entry point.

## Constructor project yang digunakan

Constructor bukan method biasa, tetapi dicatat agar alur dependency injection yang relevan tidak hilang. Constructor primary dipanggil melalui constructor overload atau dibuat oleh container DI.

| Constructor | Akses | Cara digunakan |
|---|---|---|
| `dataSourceSolver(iCLIparser)` | `public` | Di-resolve oleh `Program.Main` untuk membaca input |
| `dataSourceSolver(object?, iCLIparser)` | `internal` primary | Dipanggil oleh constructor public di atas |
| `jsonProcess(dataSourceSolver, iCLIparser, JObjectSolver)` | `internal` primary | Dibuat DI saat cabang JSON meminta `jsonProcess`; juga dependency `projectionService` |
| `JObjectSolver(IServiceProvider, dataSourceSolver, iCLIparser)` | `public` | Dibuat DI sebagai dependency `jsonProcess` |
| `JObjectSolver(object?, iCLIparser)` | `internal` primary | Dipanggil oleh constructor public di atas |
| `JArraySolver(dataSourceSolver)` | `public` | Dibuat DI untuk `asTable`; juga dapat diminta oleh `JObjectSolver` |
| `JArraySolver(object?, dataSourceSolver)` | `internal` primary | Dipanggil oleh constructor public di atas |
| `asTable(JArraySolver)` | `internal` primary | Dibuat DI pada cabang table |
| `spreader(dataSourceSolver, iCLIparser)` | `internal` primary | Dibuat DI pada cabang spread |
| `projectionService(jsonProcess, iCLIparser)` | `internal` primary | Dibuat DI pada cabang format projection atau wrap |
| `wrapper(dataSourceSolver, projectionService)` | `internal` primary | Dibuat DI pada cabang wrap |

Property seperti `dataSource` dan `jObject`, accessor compiler-generated, serta API library/framework sengaja tidak dihitung sebagai method project.
