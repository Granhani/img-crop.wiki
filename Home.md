Imagem Crop
=====================

Instalação
-------------------------------
Copie o diretório imgcrop dentro do seu projeto.
inclua na página os seguintes arquivos.

1. libs/imgcrop/css/img-crop.css
2. libs/imgcrop/js/jquery.js
3. libs/imgcrop/js/img-crop.js 

Quick Start
-------------------------------

1. HTMl:
```
<form id="myForm">
    <div class="form-group">
        <!-- a class .openCrop inicia a função -->
        <!-- botão para adicionar a nova imagem -->
        <a href="#myForm" class="btn btn-info openCrop">Enviar Imagem</a>
    </div>
    <div class="hidden">
        <!-- extAccept: quais tipos de arquivo são aceitos -->
        <!-- se nenhum valor for passado default: .jpg,.jpeg,.png  -->
        <input type="text" name="extAccept" value="jpg,png">
        
        <!-- cropSize: o tamanho que a imagem final deve ter -->
        <!-- dimensões do corte width x height -->
        <input type="text" name="cropSize"  value="500x150">

        <!-- cropPath: o caminho de destino onde o arquivo sera salvo -->
        <!-- diretório e nome do arquivo -->
        <input type="text" name="cropPath"  value="foto/crp/cortada.png">
    </div>
</form>
```
		
License
-------------------------------
[Included as per request of an user in github]

As far as license for this plugin goes, here is the gist:

1. No attribution in any form is needed.
2. I accept no responsibility if this plugin breaks / cause any issue in your project.
3. Do not sell this plugin by itself as a commercial project however you can include this freely as part of any project (commercial or otherwise).
