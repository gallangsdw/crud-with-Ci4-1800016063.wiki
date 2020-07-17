Hallo Gallang disini, dan ini adalah langkah-langkah Membuat aplikasi CRUD dengan CodeIgniter 4. Dari beberapa Framework PHP, Codeigniter merupakan salah satu framework yang paling sering dipakai. Codeigniter adalah framework untuk menciptakan dan mengembangkan situs atau aplikasi dengan cepat yang berbasis MVC (Model-View-Controller). Ketika seorang pengguna melakukan permintaan untuk suatu resource, controller yang akan memberi respon pertama. “Controller” akan memahami permintaan pengguna dan melakukan permintaan data yang diperlukan dari “Model”. Tidak perlu berlama-lama mari kita coba

### Mempersiapkan database

sebelum kita membuat aplikasi CRUD dengan CodeIgniter, ada baiknya kita membuat database terlebih dahulu. kali ini database yang dibuat bernama `databuser` dengan tabel bernama `user` dan strukturnya seperti dibawah ini

<img width="768" alt="db" src="https://user-images.githubusercontent.com/62320260/87676820-45087400-c7a3-11ea-93e8-8e3b45fc0c4d.PNG">

> jangan lupa nyalakan XAMPP terlebih dahulu

Setelah database sudah siap sekarang mari kita buat konfigurasikan database dengan CodeIgniternya, masuk ke file `app/config/database.php` lalu tuliskan kode seperti dibawah sesuai database yang telah dibuat

```
/**
	 * The default database connection.
	 *
	 * @var array
	 */
	public $default = [
		'DSN'      => '',
		'hostname' => 'localhost',
		'username' => 'root',
		'password' => '',
		'database' => 'datauser',
		'DBDriver' => 'MySQLi',
		'DBPrefix' => '',
		'pConnect' => false,
		'DBDebug'  => (ENVIRONMENT !== 'production'),
		'cacheOn'  => false,
		'cacheDir' => '',
		'charset'  => 'utf8',
		'DBCollat' => 'utf8_general_ci',
		'swapPre'  => '',
		'encrypt'  => false,
		'compress' => false,
		'strictOn' => false,
		'failover' => [],
		'port'     => 3306,
	];

```

<img width="602" alt="config db" src="https://user-images.githubusercontent.com/62320260/87677565-1ccd4500-c7a4-11ea-80a3-b10f9d64da8a.PNG">

### Membuat model untuk sistem Login

untuk menghubungkan database dengan CI maka perlu membuat modelnya terlebih dahulu. Buatlah file `M_User.php` pada folder `Models` dengan kode sebagai berikut
```
<?php

namespace App\Models;

use CodeIgniter\Model;

class M_user extends Model
{
	protected $table = 'user';

	public function get_data($email, $password)
	{
		return $this->db->table($this->table)
			->where(array('email' => $email, 'pass' => $password))
			->get()->getRowArray();
	}
}
```

<img width="639" alt="Model login" src="https://user-images.githubusercontent.com/62320260/87678172-d2989380-c7a4-11ea-907a-84d4fa852e7a.PNG">

sesuaikan kode diatas dengan nama row pada tabel database yang dibuat.

### Membuat controller sistem login

kemudian kita buat controller untuk menghubungkan model dengan viewsnya. pada folder `controllers` buatlah file dengan nama `Login.php`. disini kita akan membuat method login action dan logout, kode sebagai berikut
```
<?php namespace App\Controllers;

use App\Models\M_user;

class Login extends BaseController
{
	public function index()
	{
		return view('form');
   }
   
   public function login_action() 
   {
      $muser = new M_user();

      $email = $this->request->getPost('email');
      $password = $this->request->getPost('password');

      $cek = $muser->get_data($email, $password);

      if (($cek['email'] == $email) && ($cek['pass'] == $password))
      {
         session()->set('email', $cek['email']);
         session()->set('nama', $cek['nama']);
         session()->set('id', $cek['id']);
         return redirect()->to(base_url('user'));
      } else {
         session()->setFlashdata('gagal', 'Username / Password salah');
         return redirect()->to(base_url('login'));
      }
   }

   public function logout() 
   {
      session()->destroy();
      return redirect()->to(base_url('login'));
   }

}

```

<img width="670" alt="login controller" src="https://user-images.githubusercontent.com/62320260/87679167-0d4efb80-c7a6-11ea-8b19-b5045c752c13.PNG">

Kemudian kita buat controller `user` untuk menampilkan view jika user berhasil masuk/login. Kodenya seperti dibawah ini
```
<?php

namespace App\Controllers;

use App\Models\M_user;

class User extends BaseController
{
   public function index()
   {
      if (session()->get('nama') == '') {
         session()->setFlashdata('gagal', 'Anda belum login');
         return redirect()->to(base_url('login'));
      }

      return view('view', $data);
   }
}
```

Jika sudah mari lanjut ke langkah berikutnya

### Membuat views untuk login

selanjutnya adalah membuat tampilan views untuk form loginnya dengan bootstrap pada folder `views` dan file `form.php`, kodenya seperti dibawah ini
```
<!doctype html>
<html lang="en">

<head>
   <!-- Required meta tags -->
   <meta charset="utf-8">
   <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no">

   <!-- Bootstrap CSS -->
   <link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.5.0/css/bootstrap.min.css" integrity="sha384-9aIt2nRpC12Uk9gS9baDl411NQApFmC26EwAOH8WgZl5MYYxFfc+NcPb1dKGj7Sk" crossorigin="anonymous">

   <title>Masuk dulu</title>
</head>

<body>
   <div class="container">
      <div class="row">
         <div class="col-md-4 mx-auto pt-5">
            <form method="POST" action="<?= base_url('login/login_action'); ?>">
               <div class="form-group">
                  <label for="email">Email kamu</label>
                  <input type="email" name="email" class="form-control" id="email" aria-describedby="emailHelp">
               </div>
               <div class="form-group">
                  <label for="password">Kata sandi</label>
                  <input type="password" name="password" class="form-control" id="password">
               </div>
               <button type="submit" class="btn btn-primary">Login</button>
            </form>
            <p>
               <?php if(!empty(session()->getFlashdata('gagal'))) { ?>
                  <div class="alert alert-warning">
                     <?php echo session()->getFlashdata('gagal') ?>
                  </div>
               <?php } ?>
             </p>
         </div>
      </div>
   </div>

   <!-- Optional JavaScript -->
   <!-- jQuery first, then Popper.js, then Bootstrap JS -->
   <script src="https://code.jquery.com/jquery-3.5.1.slim.min.js" integrity="sha384-DfXdz2htPH0lsSSs5nCTpuj/zy4C+OGpamoFVy38MVBnE+IbbVYUew+OrCXaRkfj" crossorigin="anonymous"></script>
   <script src="https://cdn.jsdelivr.net/npm/popper.js@1.16.0/dist/umd/popper.min.js" integrity="sha384-Q6E9RHvbIyZFJoft+2mJbHaEWldlvI9IOYy5n3zV9zzTtmI3UksdQRVvoxMfooAo" crossorigin="anonymous"></script>
   <script src="https://stackpath.bootstrapcdn.com/bootstrap/4.5.0/js/bootstrap.min.js" integrity="sha384-OgVRvuATP1z7JjHLkuOU7Xw704+h835Lr+6QL9UvYjZE3Ipu6Tp75j7Bh/kR0JKI" crossorigin="anonymous"></script>
</body>
</html>
```

<img width="677" alt="form php" src="https://user-images.githubusercontent.com/62320260/87680358-87cc4b00-c7a7-11ea-8b6e-a8de5cf3f482.PNG">

langkah selanjutnya adalah membuat halaman view untuk usernya

### halaman Views untuk sistem login

Jika berhasil login maka user akan didirect pada halaman ini, buat file bernama `view.php` pada folder `views`. kodenya akan sperti dibawah ini
```
<!doctype html>
<html lang="en">

<head>
   <!-- Required meta tags -->
   <meta charset="utf-8">
   <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no">

   <!-- Bootstrap CSS -->
   <link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.5.0/css/bootstrap.min.css" integrity="sha384-9aIt2nRpC12Uk9gS9baDl411NQApFmC26EwAOH8WgZl5MYYxFfc+NcPb1dKGj7Sk" crossorigin="anonymous">
   <title>User</title>
</head>

<body>
<nav class="navbar navbar-expand-lg navbar-light bg-light">
  <button class="navbar-toggler" type="button" data-toggle="collapse" data-target="#navbarNav" aria-controls="navbarNav" aria-expanded="false" aria-label="Toggle navigation">
  <span class="navbar-toggler-icon"></span>
  </button>
  <div class="collapse navbar-collapse" id="navbarNav">
    <ul class="navbar-nav">
      <li class="nav-item active">
        <a class="nav-link" href="/">Tambah Data <span class="sr-only">(current)</span></a>
      </li>
      <li class="nav-item">
        <a class="nav-link" href="" tabindex="-1" aria-disabled="true">Logout</a>
      </li>
    </ul>
  </div>
</nav>

   <div class="container mt-3">
      <h1>Selamat datang, <?= session()->get('nama'); ?>!</h1><br>
   </div>

   <!-- Optional JavaScript -->
   <!-- jQuery first, then Popper.js, then Bootstrap JS -->
   <script src="https://code.jquery.com/jquery-3.5.1.slim.min.js" integrity="sha384-DfXdz2htPH0lsSSs5nCTpuj/zy4C+OGpamoFVy38MVBnE+IbbVYUew+OrCXaRkfj" crossorigin="anonymous"></script>
   <script src="https://cdn.jsdelivr.net/npm/popper.js@1.16.0/dist/umd/popper.min.js" integrity="sha384-Q6E9RHvbIyZFJoft+2mJbHaEWldlvI9IOYy5n3zV9zzTtmI3UksdQRVvoxMfooAo" crossorigin="anonymous"></script>
   <script src="https://stackpath.bootstrapcdn.com/bootstrap/4.5.0/js/bootstrap.min.js" integrity="sha384-OgVRvuATP1z7JjHLkuOU7Xw704+h835Lr+6QL9UvYjZE3Ipu6Tp75j7Bh/kR0JKI" crossorigin="anonymous"></script>
</body>
</html>
```

<img width="678" alt="view php" src="https://user-images.githubusercontent.com/62320260/87682629-425d4d00-c7aa-11ea-857f-0f58d2cc3a2a.PNG">

pada tampilan diatas kita menambahkan navbar dengan button tambah data dan logout, untuk script logoutnya silahkan tambahkan kode dibawah ini 
```
<li class="nav-item">
        <a class="nav-link" href="<?= base_url('login/logout'); ?>" tabindex="-1" aria-disabled="true">Logout</a>
      </li>
```

jika sistem login telah berhasil dibuat mari kita lanjutkan dengan membuat aplikasi CRUDnya.

### Menambahkan Method pada Model

kali ini kita kan menambahkan beberapa method yang dibutuhkan, pertama adalah `get_user` yang digunakan untuk menampilkan data user yang telah tersimpan pada database. Kodenya akan seperti dibawah ini
```
public function get_user($id = false)
	{
		if ($id === false) {
			return $this->findAll();
		}

		return $this->getWhere(['id' => $id]);
	}
```
kemudian tambahkan juga method `saveUser` untuk menyimpan data user saat melakukan penambahan data. kodenya seperti berikut
```
public function saveUser($data)
	{
		$query = $this->db->table($this->table)
			->insert($data);
		return $query;
	}
```
setelah itu kita buat method `deleteUser` yang berguna tidak lain tidak bukan untuk menghapus data user
```
public function deleteUser($id)
	{
		$query = $this->db->table($this->table)
			->delete(['id' => $id]);
		return $query;
	}
```
kemudian method yang terakhir adalah `updateUser` untuk melakukan perubahan data pada user, method ini sedikit berbeda dengan `saveUser` karena pada method `saveUser` akan menambahkan row baru pada database sendangkan method ini tidak
```
public function updateUser($data, $id)
	{
		return $this->db->table('user')->update($data, ['id' => $id]);
	}
```

jika sudah maka tampilan model `M_User.php` akan seperti ini

<img width="680" alt="model crud" src="https://user-images.githubusercontent.com/62320260/87746735-850b3d80-c81b-11ea-8d69-ea13ba76d44b.PNG">

### Menambahkan method pada controller

Setelah selesai bermain-main dengan model sekarang kita buat beberapa method pada file `user` sebagai controllernya. sesuaikan kode pada `function index()` menjadi seperti dibawah ini. ada beberapa tambahan kode untuk menampilkan daftar user

```
   public function index()
   {
      if (session()->get('nama') == '') {
         session()->setFlashdata('gagal', 'Anda belum login');
         return redirect()->to(base_url('login'));
      }

      $model = new M_user();
      $data['user'] = $model->get_user();

      return view('view', $data);
   }
```

lalu kita buat juga method `tambahdata()` dan `save()` yang berguna untuk menampikan halaman tambah data dan menyimpan data yang dimasukkan. kodenya seperti dibawah ini
```
 public function tambahdata()
   {
      echo view('view_tambah');
   }

   public function save()
   {
      $model = new M_user();
      $data = [
         'nama' => $this->request->getPost('nama'),
         'email' => $this->request->getPost('email'),
         'pass' => $this->request->getPost('pass')
      ];
      $model->saveUser($data);
      return redirect()->to('/user');
   }
```
jika sudah, lalu kita buat method `delete` yang berguna untuk menghapus data user yang akan diolah oleh model tadi
```
public function delete($id)
   {
      $model = new M_user();
      $model->deleteUser($id);
      return redirect()->to('/user');
   }
```
Kemudian yang terakhir adalah membuat method `edit()` dan `updateData()` yang berguna untuk menampilkan halaman edit dan menyimpan hasil perubahannya
```
 public function edit($id)
   {
      $model = new M_user();
      $data['user'] = $model->get_user($id)->getRow();
      return view('view_edit', $data);
   }

   public function updateData()
   {
      $model = new M_user();
      $id = $this->request->getPost('id');
      $data = [
         'nama' => $this->request->getPost('nama'),
         'email' => $this->request->getPost('email')
      ];
      $model->updateUser($data, $id);
      return redirect()->to('/user');
   }
   //--------------------------------------------------------------------

}
```
maka tampilan dari controller `user.php` akan seperti dibawah ini

<img width="674" alt="user cntrl" src="https://user-images.githubusercontent.com/62320260/87748098-32cc1b80-c81f-11ea-9912-f1d774fb6cdb.PNG">

### membuat halaman view

untuk menampilkan data user maka bukalah file `view.php` pada folder `views` dan sesuaikan kodenya menjadi seperti dibawah ini
```
<!doctype html>
<html lang="en">

<head>
   <!-- Required meta tags -->
   <meta charset="utf-8">
   <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no">

   <!-- Bootstrap CSS -->
   <link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.5.0/css/bootstrap.min.css" integrity="sha384-9aIt2nRpC12Uk9gS9baDl411NQApFmC26EwAOH8WgZl5MYYxFfc+NcPb1dKGj7Sk" crossorigin="anonymous">

   <script src="https://code.jquery.com/jquery-3.5.1.min.js"></script>

   <script>
      $(function() {
         $('#save').click(function() {
            $('#myForm').submit()
            $('#tambahdata').modal('hide')
         })
      })
   </script>

   <title>User</title>
</head>

<body>
<nav class="navbar navbar-expand-lg navbar-light bg-light">
  <button class="navbar-toggler" type="button" data-toggle="collapse" data-target="#navbarNav" aria-controls="navbarNav" aria-expanded="false" aria-label="Toggle navigation">
  <span class="navbar-toggler-icon"></span>
  </button>
  <div class="collapse navbar-collapse" id="navbarNav">
    <ul class="navbar-nav">
      <li class="nav-item active">
        <a class="nav-link" href="/user/tambahdata">Tambah Data <span class="sr-only">(current)</span></a>
      </li>
      <li class="nav-item">
        <a class="nav-link" href="<?= base_url('login/logout'); ?>" tabindex="-1" aria-disabled="true">Logout</a>
      </li>
    </ul>
  </div>
</nav>

   <div class="container mt-3">
      <h1>Selamat datang, <?= session()->get('nama'); ?>!</h1><br>
      <table class="table table-hover">
         <thead class="thead-dark">
            <tr>
               <th scope="col">nama</th>
               <th scope="col">email</th>
               <th scope="col">Aksi</th>
            </tr>
         </thead>
         <tbody>
            <?php foreach ($user as $row) : ?>
               <tr>
                  <td><?= $row['nama']; ?></td>
                  <td><?= $row['email']; ?></td>
                  <td>
                     <a class="btn btn-success" href="/user/edit/<?= $row['id']; ?>" role="button">ubah</a>
                     <a class="btn btn-danger text-white" onclick="hapusData(<?= $row['id']; ?>)" role="button">hapus</a>
                  </td>
               </tr>
            <?php endforeach; ?>
         </tbody>
      </table>
   </div>

   <script>
      function hapusData(id) {
         message = confirm('are sure want to delete this data ?')

         if (message) {
            window.location.href = ("<?= base_url('user/delete'); ?>") + "/" + id
         } else return false
      }
   </script>

   <!-- Optional JavaScript -->
   <!-- jQuery first, then Popper.js, then Bootstrap JS -->
   <script src="https://code.jquery.com/jquery-3.5.1.slim.min.js" integrity="sha384-DfXdz2htPH0lsSSs5nCTpuj/zy4C+OGpamoFVy38MVBnE+IbbVYUew+OrCXaRkfj" crossorigin="anonymous"></script>
   <script src="https://cdn.jsdelivr.net/npm/popper.js@1.16.0/dist/umd/popper.min.js" integrity="sha384-Q6E9RHvbIyZFJoft+2mJbHaEWldlvI9IOYy5n3zV9zzTtmI3UksdQRVvoxMfooAo" crossorigin="anonymous"></script>
   <script src="https://stackpath.bootstrapcdn.com/bootstrap/4.5.0/js/bootstrap.min.js" integrity="sha384-OgVRvuATP1z7JjHLkuOU7Xw704+h835Lr+6QL9UvYjZE3Ipu6Tp75j7Bh/kR0JKI" crossorigin="anonymous"></script>
</body>
</html>
```

<img width="675" alt="view crud" src="https://user-images.githubusercontent.com/62320260/87755557-657f0f80-c831-11ea-9d29-ae6dd5f6753a.PNG">

Kode diatas terdapat tambahan berupa script untuk memanggil tambah data, tabel untuk menampilkan data user yang sudah tersimpan di database dan juga alert jika melakukan delete data.

### Membuat Halaman view edit

selanjutnya kita akan membuat halaman untuk mengubah data/edit atau update. kode yang digunakan hampir sama dengan form namun ada beberapa penyesuaian menjadi seperti berikut
```
<!doctype html>
<html lang="en">

<head>
   <!-- Required meta tags -->
   <meta charset="utf-8">
   <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no">

   <!-- Bootstrap CSS -->
   <link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.5.0/css/bootstrap.min.css" integrity="sha384-9aIt2nRpC12Uk9gS9baDl411NQApFmC26EwAOH8WgZl5MYYxFfc+NcPb1dKGj7Sk" crossorigin="anonymous">

   <title>Ubah data</title>
</head>
<body>
   <div class="container">
   <div class="row">
      <div class="col-md-4 mx-auto pt-5">
      <h2>Ubah Data</h2><br>
      <form action="/user/updateData" method="POST">
         <div class="form-group">
            <input type="text" class="form-control" name="user_id" value="<?= $user->id; ?>" readonly>
         </div>
         <div class="form-group">
            <input type="text" class="form-control" name="user_nama" value="<?= $user->nama; ?>">
         </div>
         <div class="form-group">
            <input type="text" class="form-control" name="user_email" value="<?= $user->email; ?>">
         </div>
         <div class="form-group">
            <input type="text" class="form-control" name="user_pass" value="<?= $user->pass; ?>" readonly>
         </div>
         <button class="btn btn-primary" type="submit">Simpan</button>
      </form>
   </div>
   </div>
   </div>

   <!-- Optional JavaScript -->
   <!-- jQuery first, then Popper.js, then Bootstrap JS -->
   <script src="https://code.jquery.com/jquery-3.5.1.slim.min.js" integrity="sha384-DfXdz2htPH0lsSSs5nCTpuj/zy4C+OGpamoFVy38MVBnE+IbbVYUew+OrCXaRkfj" crossorigin="anonymous"></script>
   <script src="https://cdn.jsdelivr.net/npm/popper.js@1.16.0/dist/umd/popper.min.js" integrity="sha384-Q6E9RHvbIyZFJoft+2mJbHaEWldlvI9IOYy5n3zV9zzTtmI3UksdQRVvoxMfooAo" crossorigin="anonymous"></script>
   <script src="https://stackpath.bootstrapcdn.com/bootstrap/4.5.0/js/bootstrap.min.js" integrity="sha384-OgVRvuATP1z7JjHLkuOU7Xw704+h835Lr+6QL9UvYjZE3Ipu6Tp75j7Bh/kR0JKI" crossorigin="anonymous"></script>
</body>

</html>
``` 
<img width="673" alt="view edit" src="https://user-images.githubusercontent.com/62320260/87756461-281b8180-c833-11ea-9b22-0af3d1208d54.PNG">

dari kode diatas setiap class input memilki value yang sesuai dengan row pada database untuk menampilkan masing-masing nilainya

### Membuat halaman view tambah data

kemudian kita buat halaman tampilan untuk menambah data dengan nama `view_tambah` dengan kode seperti dibawah ini
```
<!doctype html>
<html lang="en">

<head>
   <!-- Required meta tags -->
   <meta charset="utf-8">
   <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no">

   <!-- Bootstrap CSS -->
   <link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.5.0/css/bootstrap.min.css" integrity="sha384-9aIt2nRpC12Uk9gS9baDl411NQApFmC26EwAOH8WgZl5MYYxFfc+NcPb1dKGj7Sk" crossorigin="anonymous">

   <title>tambah data</title>
</head>

<body>
   <div class="container">
   <div class="row">
      <div class="col-md-4 mx-auto pt-5">
         <h2>Tambah Data</h2> <br>
            <form action="/user/save" method="POST">
               <div class="form-group">
               
                  <input type="text" class="form-control" name="nama" placeholder="Nama">
               </div>
               <div class="form-group">
                  <input type="text" class="form-control" name="email" placeholder="Email">
               </div>
               <div class="form-group">
                  <input type="password" class="form-control" name="pass" placeholder="password">
               </div>
               <button class="btn btn-primary" type="submit">Simpan</button>
            </form>
      </div>
     </div> 
   </div>

   <!-- Optional JavaScript -->
   <!-- jQuery first, then Popper.js, then Bootstrap JS -->
   <script src="https://code.jquery.com/jquery-3.5.1.slim.min.js" integrity="sha384-DfXdz2htPH0lsSSs5nCTpuj/zy4C+OGpamoFVy38MVBnE+IbbVYUew+OrCXaRkfj" crossorigin="anonymous"></script>
   <script src="https://cdn.jsdelivr.net/npm/popper.js@1.16.0/dist/umd/popper.min.js" integrity="sha384-Q6E9RHvbIyZFJoft+2mJbHaEWldlvI9IOYy5n3zV9zzTtmI3UksdQRVvoxMfooAo" crossorigin="anonymous"></script>
   <script src="https://stackpath.bootstrapcdn.com/bootstrap/4.5.0/js/bootstrap.min.js" integrity="sha384-OgVRvuATP1z7JjHLkuOU7Xw704+h835Lr+6QL9UvYjZE3Ipu6Tp75j7Bh/kR0JKI" crossorigin="anonymous"></script>
</body>

</html>
```

<img width="675" alt="view tambah" src="https://user-images.githubusercontent.com/62320260/87763068-53f03480-c83e-11ea-8396-d63caf6de1d1.PNG">

Cara kerja dari kode diatas sebenarnya hampir sama dengan login form namun data yang dikirim adalah ke controller `user.php` dan ke method `save` pada controller tersebut

### Hasil

Langkah terakhir adalah mencobanya, jangan lupa tulis `c:/xampp/php/php spark serve` pada terminal dan mari kita coba

<img width="596" alt="coba login" src="https://user-images.githubusercontent.com/62320260/87762941-15f31080-c83e-11ea-983d-28acb8783d20.PNG">

setalah berhasil login maka akan didirect ke halaman view seperti ini

<img width="931" alt="coba view" src="https://user-images.githubusercontent.com/62320260/87762946-17bcd400-c83e-11ea-9318-22e276b278c5.PNG">

mari kita coba lihat terlebih dahulu isi databasenya

<img width="382" alt="db sblm tambah" src="https://user-images.githubusercontent.com/62320260/87762945-17bcd400-c83e-11ea-9620-b3456dad8a17.PNG">

pada tabel tersebut terdapat 4 data, mari kita tambahkan data dengan mengeklik tombol tambah data pada aplikasi CRUD yang sudah kita buat tadi

<img width="549" alt="coba tambah" src="https://user-images.githubusercontent.com/62320260/87762944-17243d80-c83e-11ea-84dd-edcf97852198.PNG">

jika sudah disimpan maka otomatis akan didirect ke halaman awal dan tampilan menjadi seperti ini

<img width="902" alt="view stlh tambah" src="https://user-images.githubusercontent.com/62320260/87762966-1e4b4b80-c83e-11ea-984b-0b21af590f23.PNG">

data pada database pun juga bertambah

<img width="399" alt="db stlh tambah" src="https://user-images.githubusercontent.com/62320260/87763794-88182500-c83f-11ea-82b7-cdf0b0af0b3d.PNG">

lalu kita coba melakukan perubahan atau update seperti dibawah ini

<img width="595" alt="coba edit" src="https://user-images.githubusercontent.com/62320260/87762949-18ee0100-c83e-11ea-8e36-7eb3c0b03e33.PNG">

jika sudah disimpan maka otomatis tampilan data akan berubah seperti ini

<img width="908" alt="view stlh edit" src="https://user-images.githubusercontent.com/62320260/87762961-1db2b500-c83e-11ea-9f56-f4e61ef1c933.PNG">

kemudian kita akan mencoba menghapus data tersebut dan akan muncul alert seperti berikut

<img width="912" alt="coba hapus" src="https://user-images.githubusercontent.com/62320260/87762950-19869780-c83e-11ea-991f-6999373752b1.PNG">

jika sudah dihapus maka halaman awal akan otomatis menjadi seperti berikut

<img width="931" alt="coba view" src="https://user-images.githubusercontent.com/62320260/87762946-17bcd400-c83e-11ea-9318-22e276b278c5.PNG">

### Tentang Penulis
> Wiki ini ditulis oleh Gallang Sadewa, beberapa langkah yang disertai dengan screenshot ada yang sedikit berbeda karena ada penyesuaian agar tidak terjadi error

> Made with love by [@gallangsdw](https://www.instagram.com/gallangsdw/)
