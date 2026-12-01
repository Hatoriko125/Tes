buat folder nya lewat terminal : composer create-project laravel/laravel crud-barang
masuk ke folder yang udah dibuat
buat db di http://localhost/phpmyadmin, db saja table ga
di vscode cari .env, ubah menjadi DB_CONNECTION=mysql DB_HOST=127.0.0.1 DB_PORT=3306 DB_DATABASE=crud_barang DB_USERNAME=root DB_PASSWORD=
cek menggunakan command php artisan migrate
ke terminal ketik php artisan make:model Barang -m
bikin struktur barang di vscode bagian database - migration
didalam migration, dibawah code function tambahkan : 
Schema::create('barangs', function (Blueprint $table) {
    $table->id();
    $table->string('kode_barang')->unique();
    $table->string('nama_barang');
    $table->string('kategori');
    $table->integer('stok');
    $table->string('satuan');
    $table->timestamps();
});
abis itu save, terus php artisan migrate
Kalau berhasil buka di vscode bagian app/Models/Barang.php
isi 
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Barang extends Model
{
    protected $fillable = [
        'kode_barang',
        'nama_barang',
        'kategori',
        'stok',
        'satuan',
    ];
}
abis itu di terminal php artisan make:controller BarangController
Buka file di vscode app/Http/Controllers/BarangController.php
Isi menjadi 
<?php

namespace App\Http\Controllers;

use App\Models\Barang;
use Illuminate\Http\Request;

class BarangController extends Controller
{
    public function index()
    {
        $barang = Barang::all();

        return view('barang.index', compact('barang'));
    }

    public function create()
    {
        return view('barang.create');
    }

    public function store(Request $request)
    {
        $request->validate([
            'kode_barang' => 'required|unique:barangs,kode_barang',
            'nama_barang' => 'required',
            'kategori' => 'required',
            'stok' => 'required|integer|min:0',
            'satuan' => 'required',
        ]);

        Barang::create([
            'kode_barang' => $request->kode_barang,
            'nama_barang' => $request->nama_barang,
            'kategori' => $request->kategori,
            'stok' => $request->stok,
            'satuan' => $request->satuan,
        ]);

        return redirect('/barang')
            ->with('success', 'Barang berhasil ditambahkan.');
    }

    public function edit($id)
    {
        $barang = Barang::findOrFail($id);

        return view('barang.edit', compact('barang'));
    }

    public function update(Request $request, $id)
    {
        $barang = Barang::findOrFail($id);

        $request->validate([
            'kode_barang' => 'required',
            'nama_barang' => 'required',
            'kategori' => 'required',
            'stok' => 'required|integer|min:0',
            'satuan' => 'required',
        ]);

        $barang->update([
            'kode_barang' => $request->kode_barang,
            'nama_barang' => $request->nama_barang,
            'kategori' => $request->kategori,
            'stok' => $request->stok,
            'satuan' => $request->satuan,
        ]);

        return redirect('/barang')
            ->with('success', 'Barang berhasil diubah.');
    }

    public function destroy($id)
    {
        $barang = Barang::findOrFail($id);

        $barang->delete();

        return redirect('/barang')
            ->with('success', 'Barang berhasil dihapus.');
    }
}
Di folder resources/View, bikin new folder dengan folder bernama barang. Yang berisikan new file bernama index.blade.php create.blade.php dan edit.blade.php
Pada index.blade isi seperti :
<!DOCTYPE html>
<html>
<head>
    <title>Data Barang</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 40px;
        }

        h1 {
            margin-bottom: 20px;
        }

        a {
            text-decoration: none;
        }

        .btn-tambah {
            display: inline-block;
            background: green;
            color: white;
            padding: 10px 15px;
            border-radius: 5px;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 20px;
        }

        th,
        td {
            border: 1px solid #ddd;
            padding: 10px;
        }

        th {
            background: #f2f2f2;
        }

        .btn-edit {
            background: orange;
            color: white;
            padding: 7px 10px;
            border-radius: 4px;
        }

        .btn-hapus {
            background: red;
            color: white;
            padding: 7px 10px;
            border: none;
            border-radius: 4px;
            cursor: pointer;
        }
    </style>
</head>

<body>

<h1>Data Barang</h1>

@if(session('success'))
    <p style="color: green;">
        {{ session('success') }}
    </p>
@endif

<a href="/barang/create" class="btn-tambah">
    + Tambah Barang
</a>

<table>

    <thead>
        <tr>
            <th>No</th>
            <th>Kode Barang</th>
            <th>Nama Barang</th>
            <th>Kategori</th>
            <th>Stok</th>
            <th>Satuan</th>
            <th>Aksi</th>
        </tr>
    </thead>

    <tbody>

        @forelse($barang as $item)

        <tr>
            <td>{{ $loop->iteration }}</td>

            <td>
                {{ $item->kode_barang }}
            </td>

            <td>
                {{ $item->nama_barang }}
            </td>

            <td>
                {{ $item->kategori }}
            </td>

            <td>
                {{ $item->stok }}
            </td>

            <td>
                {{ $item->satuan }}
            </td>

            <td>

                <a href="/barang/{{ $item->id }}/edit"
                   class="btn-edit">
                    Edit
                </a>

                <form action="/barang/{{ $item->id }}"
                      method="POST"
                      style="display: inline;">

                    @csrf
                    @method('DELETE')

                    <button type="submit"
                            class="btn-hapus"
                            onclick="return confirm('Yakin ingin menghapus barang ini?')">
                        Hapus
                    </button>

                </form>

            </td>
        </tr>

        @empty

        <tr>
            <td colspan="7" style="text-align: center;">
                Belum ada data barang.
            </td>
        </tr>

        @endforelse

    </tbody>

</table>

</body>
</html>

Pada file create.blade, isi : 
<!DOCTYPE html>
<html>
<head>
    <title>Tambah Barang</title>
</head>

<body>

<h1>Tambah Barang</h1>

@if($errors->any())

    <div style="color: red;">

        <ul>
            @foreach($errors->all() as $error)
                <li>{{ $error }}</li>
            @endforeach
        </ul>

    </div>

@endif

<form action="/barang" method="POST">

    @csrf

    <p>
        <label>Kode Barang</label><br>

        <input type="text"
               name="kode_barang"
               value="{{ old('kode_barang') }}">
    </p>

    <p>
        <label>Nama Barang</label><br>

        <input type="text"
               name="nama_barang"
               value="{{ old('nama_barang') }}">
    </p>

    <p>
        <label>Kategori</label><br>

        <input type="text"
               name="kategori"
               value="{{ old('kategori') }}">
    </p>

    <p>
        <label>Stok</label><br>

        <input type="number"
               name="stok"
               value="{{ old('stok') }}">
    </p>

    <p>
        <label>Satuan</label><br>

        <input type="text"
               name="satuan"
               value="{{ old('satuan') }}">
    </p>

    <button type="submit">
        Simpan
    </button>

</form>

<br>

<a href="/barang">
    ← Kembali
</a>

</body>
</html>

Pada bagian edit.blade isi : 
<!DOCTYPE html>
<html>
<head>
    <title>Edit Barang</title>
</head>

<body>

<h1>Edit Barang</h1>

@if($errors->any())

    <div style="color: red;">

        <ul>
            @foreach($errors->all() as $error)
                <li>{{ $error }}</li>
            @endforeach
        </ul>

    </div>

@endif

<form action="/barang/{{ $barang->id }}"
      method="POST">

    @csrf
    @method('PUT')

    <p>
        <label>Kode Barang</label><br>

        <input type="text"
               name="kode_barang"
               value="{{ $barang->kode_barang }}">
    </p>

    <p>
        <label>Nama Barang</label><br>

        <input type="text"
               name="nama_barang"
               value="{{ $barang->nama_barang }}">
    </p>

    <p>
        <label>Kategori</label><br>

        <input type="text"
               name="kategori"
               value="{{ $barang->kategori }}">
    </p>

    <p>
        <label>Stok</label><br>

        <input type="number"
               name="stok"
               value="{{ $barang->stok }}">
    </p>

    <p>
        <label>Satuan</label><br>

        <input type="text"
               name="satuan"
               value="{{ $barang->satuan }}">
    </p>

    <button type="submit">
        Update
    </button>

</form>

<br>

<a href="/barang">
    ← Kembali
</a>

</body>
</html>

Setelah itu buka routes/web.php, tambahin di bawah use Illuminate\Support\Facades\Route; dengan use App\Http\Controllers\BarangController; dan : 
Route::get('/barang', [BarangController::class, 'index']);

Route::get('/barang/create', [BarangController::class, 'create']);

Route::post('/barang', [BarangController::class, 'store']);

Route::get('/barang/{id}/edit', [BarangController::class, 'edit']);

Route::put('/barang/{id}', [BarangController::class, 'update']);

Route::delete('/barang/{id}', [BarangController::class, 'destroy']);

Setelah itu coba php artisan serve dan selamat berhasil awokawok




