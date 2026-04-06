# test-html1<!DOCTYPE html>
<html lang="ar">
<head>
<meta charset="UTF-8">
<title>رفع صورة وعرض السوار</title>
<style>
  body { font-family: Arial, sans-serif; text-align: center; margin-top: 50px; }
  #bracelet { display: none; margin-top: 20px; font-size: 24px; color: blue; }
  img { max-width: 200px; margin-top: 20px; }
</style>
</head>
<body>

<h2>رفع صورة لرؤية السوار</h2>
<input type="file" id="upload" accept="image/*">
<div id="bracelet">🎁 هذا هو السوار!</div>
<img id="preview" src="" alt="معاينة الصورة">

<script>
const upload = document.getElementById('upload');
const bracelet = document.getElementById('bracelet');
const preview = document.getElementById('preview');

upload.addEventListener('change', function() {
    const file = this.files[0];
    if(file){
        const reader = new FileReader();
        reader.onload = function(e){
            preview.src = e.target.result; // عرض الصورة
            bracelet.style.display = 'block'; // إظهار السوار
        }
        reader.readAsDataURL(file);
    } else {
        preview.src = '';
        bracelet.style.display = 'none';
    }
});
</script>

</body>
</html>
