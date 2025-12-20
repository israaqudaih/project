<?php
session_start();

$hash = "";
$result = "";

if ($_SERVER["REQUEST_METHOD"] === "POST") {

    // التأكد من إدخال كلمة المرور
    if (!empty($_POST["password"])) {

        $password = $_POST["password"];

        // زر التجزئة
        if (isset($_POST["hash"])) {
            $hash = password_hash($password, PASSWORD_DEFAULT);
            $_SESSION["hash"] = $hash;
        }

        // زر التحقق
        if (isset($_POST["verify"])) {
            if (!empty($_SESSION["hash"])) {

                if (password_verify($password, $_SESSION["hash"])) {
                    $result = "✅ Match";
                } else {
                    $result = "❌ No Match";
                }

                $hash = $_SESSION["hash"];

            } else {
                $result = "❗ يجب إنشاء Hash أولاً";
            }
        }

    } else {
        $result = "⚠️ الرجاء إدخال كلمة المرور";
    }
}
?>

<!DOCTYPE html>
<html lang="ar">
<head>
    <meta charset="UTF-8">
    <title>Password Hashing</title>
    <style>
        body {
            font-family: Arial;
            direction: rtl;
            margin: 40px;
        }
        input, button {
            padding: 8px;
            margin: 5px 0;
        }
        .box {
            margin-top: 20px;
            padding: 10px;
            border: 1px solid #ccc;
        }
    </style>
</head>
<body>

<h2>PHP Password Hashing</h2>

<form method="post">
    <label>أدخل كلمة المرور:</label><br>
    <input type="password" name="password" required><br><br>

    <button type="submit" name="hash">تجزئة (Hash)</button>
    <button type="submit" name="verify">تحقق (Verify)</button>
</form>

<?php if (!empty($hash)): ?>
    <div class="box">
        <strong>🔐 Hash:</strong><br>
        <?= htmlspe
