var express =require('express');
var app=express();
var bodyParser = require('body-parser');

	app.use(express.static('client'));

	app.get('/login',function (req,res){
		res.send('hola mundo !');
	})

	app.post('/login', function(req, res){
	  res.send('Validado');
	});

	app.post('/events/all', function(req, res){
	  //var fruta = req.body.nombreUsuario;
	  res.send('Validado');
	});

app.listen(3000,function(err){
	if (err) return console.log('hubo un error'),process.exit(1)
console.log('gayalagram escuchando en el puerto 3000');
});
