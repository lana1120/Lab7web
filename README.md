# Lab7web

Nama   : Maulana malik ibrahim

Nim    : 312410185

# Belajar PHP Dasar

```
html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>PHP Dasar</title>
</head>
<body>
    <h1>Belajar PHP Dasar</h1>
    <?php
      echo "Hello World";
  ?>
</body>
</html>
```

<img width="922" height="173" alt="Cuplikan layar 2025-11-10 194818" src="https://github.com/user-attachments/assets/c67e8fb6-28c0-4c6c-90e4-fbcb4882260e" />

# Menggunakan variable

```
<h2> Menggunakan variable </h2>
<?php
$nim = "312410185";
$nama = 'Maulana Malik Ibrahim';
echo "NIM : " . $nim . "<br>";
echo "Nama : $nama";
?>
```

<img width="918" height="151" alt="Cuplikan layar 2025-11-10 195148" src="https://github.com/user-attachments/assets/fc38c34f-764b-4232-ad9a-34feecbd4d19" />

# Predefine Variable

```
<h2> Predefine Variable </h2>
<?php
echo 'Selamat Datang ' . $nama;
?>
```

<img width="911" height="130" alt="Cuplikan layar 2025-11-10 195345" src="https://github.com/user-attachments/assets/2243a383-357e-48af-8e03-aef228b62261" />

# From input

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>PHP Dasar</title>
</head>
<body>
    <h2>Form Input</h2>
    <form method="post">
    <label>Nama: </label>
    <input type="text" name="nama">
    <input type="submit" value="Kirim">
</form>
    <?php
    echo 'Selamat Datang ' . $nama;
?>
```

<img width="900" height="161" alt="Cuplikan layar 2025-11-10 195547" src="https://github.com/user-attachments/assets/85448e25-89de-49db-8fb8-a406f3fdb59b" />

# operator

```
    <h2> Operator</h2>
    <?php
    $gaji = 1000000;
    $pajak = 0.1;
    $thp = $gaji - ($gaji*$pajak);
    echo "Gaji sebelum pajak = Rp. $gaji <br>";
    echo "Gaji yang dibawa pulang = Rp. $thp";
?>
```

<img width="915" height="147" alt="Cuplikan layar 2025-11-10 200620" src="https://github.com/user-attachments/assets/582b3c71-f612-4785-9c96-62ba6529e6fa" />

# Kondisi IF
```
   <h2>Kondisi IF</h2>
<?php
    $nama_hari = date("l");
    if ($nama_hari == "Sunday") 
        { echo "Minggu";} 
    elseif ($nama_hari == "Monday") 
        {echo "Senin";} 
    else {echo "Selasa";}
?>
```
<img width="926" height="125" alt="Cuplikan layar 2025-11-10 201125" src="https://github.com/user-attachments/assets/36f528d1-16de-48e4-91e2-15f948a286f0" />


# Kondisi Switch
```
 <h2>Kondisi Switch</h2>
<?php
    $nama_hari = date("2");
    switch ($nama_hari) {case "Sunday":
    echo "Minggu";
    break;
    case "Monday":
    echo "Senin";
    break;
    case "Tuesday":
    echo "Selasa";
    break;
    default:
    echo "Sabtu";
    }
?>
```
<img width="916" height="147" alt="Cuplikan layar 2025-11-10 201132" src="https://github.com/user-attachments/assets/832a5b6e-6f50-4cd5-81fe-e8fa0f4fc533" />


# Perulangan for
```
 <h2>Perulangan for</h2>
<?php
    echo "Perulangan 1 sampai 10 <br />";
    for ($i=1; $i<=10; $i++) {
    echo "Perulangan ke: " . $i . '<br />';
    }
    echo "Perulangan Menurun dari 10 ke 1 <br />";
    for ($i=10; $i>=1; $i--) {
    echo "Perulangan ke: " . $i . '<br />';
    }
?>
```
<img width="907" height="681" alt="Cuplikan layar 2025-11-10 201149" src="https://github.com/user-attachments/assets/9a3f4e09-b6a5-4be9-aeec-8a735dae7ba2" />


# Perulangan while
```
   <h2>Perulangan while</h2>
<?php
    echo "Perulangan 1 sampai 10 <br />";
    $i=1;
    while ($i<=10) {
    echo "Perulangan ke: " . $i . '<br />';
    $i++;
    }
?>
```
<img width="902" height="365" alt="Cuplikan layar 2025-11-10 201201" src="https://github.com/user-attachments/assets/7d43e0c3-07fd-4dd1-9fad-8d39e8b49bb5" />

# Perulangan dowhile
```
    <h2>Perulangan dowhile</h2>
<?php
    echo "Perulangan 1 sampai 10 <br />";
    $i=1;
    do {
    echo "Perulangan ke: " . $i . '<br />';
    $i++;
    } while ($i<=10);
?>
```
<img width="912" height="368" alt="Cuplikan layar 2025-11-10 201212" src="https://github.com/user-attachments/assets/a01a15bb-f4af-400b-aeb3-d2026fe1f4a8" />
