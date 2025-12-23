# *RAFLI ANUGRAH RAMADHAN (312410351)* #

# 1.  CONFIG #

~~~ php
<?php
$host = "localhost";
$user = "root";
$pass = "";
$db   = "jadwal_sholat";

$conn = mysqli_connect($host, $user, $pass, $db);

if (!$conn) {
    die("Koneksi gagal: " . mysqli_connect_error());
}
?>
~~~ 

# 2. INDEX #

~~~ php 
<?php
include 'config.php';
session_start();
if (!isset($_SESSION['id_user'])) { header("Location: login.php"); }

$id_user = $_SESSION['id_user'];
$query = "SELECT * FROM jadwal_sholat WHERE id_user = '$id_user' ORDER BY tanggal DESC";
$result = mysqli_query($conn, $query);
?>

<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <title>My Sholat Schedule</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
    <style>
        body { background-color: #f8f9fa; }
        .navbar { background: #2c3e50; }
        .card { border-radius: 15px; border: none; box-shadow: 0 4px 6px rgba(0,0,0,0.1); }
    </style>
</head>
<body>

<nav class="navbar navbar-dark mb-4">
    <div class="container">
        <a class="navbar-brand" href="#">🕌 Jadwal Sholat Personal</a>
        <a href="logout.php" class="btn btn-outline-light btn-sm">Keluar</a>
    </div>
</nav>

<div class="container">
    <div class="row mb-3">
        <div class="col">
            <h4>Selamat Datang, <?php echo $_SESSION['nama']; ?>!</h4>
        </div>
        <div class="col text-end">
            <a href="tambah.php" class="btn btn-primary">+ Tambah Jadwal</a>
        </div>
    </div>

    <div class="card p-4">
        <div class="table-responsive">
            <table class="table table-hover">
                <thead class="table-light">
                    <tr>
                        <th>Kota</th>
                        <th>Tanggal</th>
                        <th>Subuh</th>
                        <th>Dzuhur</th>
                        <th>Ashar</th>
                        <th>Maghrib</th>
                        <th>Isya</th>
                    </tr>
                </thead>
                <tbody>
                    <?php while($row = mysqli_fetch_assoc($result)): ?>
                    <tr>
                        <td><strong><?php echo $row['nama_kota']; ?></strong></td>
                        <td><?php echo date('d M Y', strtotime($row['tanggal'])); ?></td>
                        <td><span class="badge bg-info text-dark"><?php echo $row['subuh']; ?></span></td>
                        <td><span class="badge bg-warning text-dark"><?php echo $row['dzuhur']; ?></span></td>
                        <td><span class="badge bg-primary"><?php echo $row['ashar']; ?></span></td>
                        <td><span class="badge bg-danger"><?php echo $row['maghrib']; ?></span></td>
                        <td><span class="badge bg-dark"><?php echo $row['isya']; ?></span></td>
                    </tr>
                    <?php endwhile; ?>
                </tbody>
            </table>
        </div>
    </div>
</div>

</body>
</html>
~~~

# 3. LOGIN #

~~~ php
<?php
include 'config.php';
session_start();
if (isset($_POST['login'])) {
    $email = $_POST['email'];
    $pass = $_POST['password'];
    $res = mysqli_query($conn, "SELECT * FROM users WHERE email='$email'");
    $user = mysqli_fetch_assoc($res);
    if ($user && password_verify($pass, $user['password'])) {
        $_SESSION['id_user'] = $user['id_user'];
        $_SESSION['nama'] = $user['nama'];
        header("Location: index.php");
    } else { $error = "Email atau Password salah!"; }
}
?>
<!DOCTYPE html>
<html>
<head>
    <title>Login</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body class="bg-light">
    <div class="container mt-5">
        <div class="row justify-content-center">
            <div class="col-md-4 card p-4">
                <h3 class="text-center">Login Jadwal Sholat</h3>
                <?php if(isset($error)) echo "<div class='alert alert-danger'>$error</div>"; ?>
                <form method="POST">
                    <input type="email" name="email" class="form-control mb-2" placeholder="Email" required>
                    <input type="password" name="password" class="form-control mb-3" placeholder="Password" required>
                    <button name="login" class="btn btn-primary w-100">Masuk</button>
                    <p class="mt-2">Belum punya akun? <a href="register.php">Daftar</a></p>
                </form>
            </div>
        </div>
    </div>
</body>
</html>
~~~

# 4. LOGOUT #

~~~ php
<?php
session_start();
session_destroy();
header("Location: login.php");
?>
~~~

# 5. REGISTER #

~~~ php
<?php
include 'config.php';
if (isset($_POST['register'])) {
    $nama = $_POST['nama'];
    $email = $_POST['email'];
    $pass = password_hash($_POST['password'], PASSWORD_DEFAULT);
    mysqli_query($conn, "INSERT INTO users (nama, email, password) VALUES ('$nama', '$email', '$pass')");
    header("Location: login.php");
}
?>
<!DOCTYPE html>
<html>
<head>
    <title>Register</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body class="bg-light">
    <div class="container mt-5">
        <div class="row justify-content-center">
            <div class="col-md-4 card p-4">
                <h3 class="text-center">Daftar Akun</h3>
                <form method="POST">
                    <input type="text" name="nama" class="form-control mb-2" placeholder="Nama Lengkap" required>
                    <input type="email" name="email" class="form-control mb-2" placeholder="Email" required>
                    <input type="password" name="password" class="form-control mb-3" placeholder="Password" required>
                    <button name="register" class="btn btn-success w-100">Daftar</button>
                    <p class="mt-2">Sudah punya akun? <a href="login.php">Login</a></p>
                </form>
            </div>
        </div>
    </div>
</body>
</html>
~~~

# 6. TAMBAH #

~~~ php
<?php
include 'config.php';
session_start();

if (isset($_POST['submit'])) {
    $id_user = $_SESSION['id_user'];
    $kota = $_POST['nama_kota'];
    $tgl = $_POST['tanggal'];
    $subuh = $_POST['subuh'];
    $dzuhur = $_POST['dzuhur'];
    $ashar = $_POST['ashar'];
    $maghrib = $_POST['maghrib'];
    $isya = $_POST['isya'];

    $sql = "INSERT INTO jadwal_sholat (id_user, nama_kota, tanggal, subuh, dzuhur, ashar, maghrib, isya) 
            VALUES ('$id_user', '$kota', '$tgl', '$subuh', '$dzuhur', '$ashar', '$maghrib', '$isya')";
    
    if (mysqli_query($conn, $sql)) {
        header("Location: index.php");
    }
}
?>

<!DOCTYPE html>
<html lang="id">
<head>
    <title>Tambah Jadwal</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body class="bg-light">
<div class="container mt-5">
    <div class="row justify-content-center">
        <div class="col-md-8">
            <div class="card p-4">
                <h3 class="mb-4 text-center">Input Jadwal Sholat Baru</h3>
                <form method="POST">
                    <div class="row mb-3">
                        <div class="col">
                            <label>Nama Kota</label>
                            <input type="text" name="nama_kota" class="form-control" placeholder="Contoh: Jakarta" required>
                        </div>
                        <div class="col">
                            <label>Tanggal</label>
                            <input type="date" name="tanggal" class="form-control" required>
                        </div>
                    </div>
                    <div class="row mb-3">
                        <div class="col"><label>Subuh</label><input type="time" name="subuh" class="form-control"></div>
                        <div class="col"><label>Dzuhur</label><input type="time" name="dzuhur" class="form-control"></div>
                        <div class="col"><label>Ashar</label><input type="time" name="ashar" class="form-control"></div>
                    </div>
                    <div class="row mb-4">
                        <div class="col"><label>Maghrib</label><input type="time" name="maghrib" class="form-control"></div>
                        <div class="col"><label>Isya</label><input type="time" name="isya" class="form-control"></div>
                    </div>
                    <button type="submit" name="submit" class="btn btn-success w-100">Simpan Jadwal</button>
                    <a href="index.php" class="btn btn-link w-100 mt-2">Batal</a>
                </form>
            </div>
        </div>
    </div>
</div>
</body>
</html>
~~~






