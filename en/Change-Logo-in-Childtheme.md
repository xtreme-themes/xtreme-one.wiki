Create a new logo in a graphic program of your choice, write down the dimension of your new logo and upload the logo via FTP in your Childtheme folder <code>images</code>. In your admin->Appearance->Xtreme One->Header you have to select Blogtitle H1 <<Logo>>. With this setting the <code>body</code> will obtain the class <code>logo</code>.

After that open the file <code>css/screen/theme.css</code> of your Childtheme and add or edit the following CSS rule:
```css
.logo #header h1 a, .logo .blogtitle a, .logo .blogtitle span{
    background: url(../../images/your-logo.png) top left no-repeat;
    width: 250px;
    height: 60px
}
```
Important: since version 1.1 you can choose between logo with or without link. If you choose without a link, the background image gets a <code>span</code>.