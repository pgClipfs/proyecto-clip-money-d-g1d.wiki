
- Agregar el path en el 'app.module' --> { path: 'giro-descubierto', component: GiroComponent, canActivate: [AuthGuard]}, el authGuard para el control, el path que tiene los * debe estar al final siempre

- Mediante el route, que te lleva a la pagina directamente --> this.router.navigate(['/giro-descubierto']);  (https://angular.io/guide/router-tutorial)

- o el routerLink con un metodo que realice controles previos al envio de la siguiente pagina --> <a class="nav-link" routerLink="/movimientos">Movimientos</a>