SecureCloud - run panra steps (ellame free)

1. Node.js (LTS, version 20 or mela) install pannunga: https://nodejs.org
2. MySQL Workbench open pannunga > File > Open SQL Script > database.sql > lightning button (Run).
   Already tables irundha data azhiyaadhu; server pudhu columns-a thaana add pannum.
3. config.js open panni YOUR_MYSQL_PASSWORD edathula unga MySQL root password podunga.
4. Indha folder-la terminal (cmd) open panni:
       npm install
       npm start
5. Browser-la: http://localhost:3000
   (HTML file-a double click panni open panna koodadhu.)

Share test: rendu account register pannunga. Oru account-la upload > Share > innoru
account email. Appuram andha account-la login panni Shared Files paarunga.
(Oru account-ku Incognito window use pannunga.)

Folders
  server.js     backend (login, files, share)
  config.js     database settings
  database.sql  tables
  public/       HTML, CSS, JS
  uploads/      upload panna files inga save aagum (server thaana create pannum)

Note: "View only" na Download button kidaikaadhu; aana browser-la open panna file-a
user save panna mudiyum. Preview: PDF, images, txt mattum.
Server restart panna thirumba login pannanum.
