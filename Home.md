<?php

/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */

/**
 * Description of control
 *
 * @author CamiloBta
 */

session_start();

class control {
    
    public function init(){
        $layout = new html();
        echo $layout->render('./plantillas/layout.html.php',
                array('valor' => 'ingreso'));
    }
    
    public function corrupAccion(){
        $objEnlace = new consultasDB();
        $value = $objEnlace->sign($_POST);
        if(count($value) > 0){
            $rol = $objEnlace->rolesId($value[0]['rol']);
            $_SESSION['doc'] = $value[0]['numero_documento'];
            echo json_encode(array('param' => 1,
                'nom_usuario' => $value[0]['nombre']." ".$value[0]['apellido'],
                'rol_apertura' => $rol[0]['id_rol']."-".$rol[0]['nombre_rol']));
        } else {
            echo json_encode(array('param' => -1,
                'msn' => 'Usuario y/o contraseña invalidos, Registrese e intente nuevamente!.'));
        }
    }
    
    public function moduloIni(){
        $layout = new html();
        echo $layout->render('./plantillas/index.html.php',
                array('valor' => 'modulo_principal'));
    }
    
    public function formAddUserIni(){
        $objEnlace = new consultasDB();
        $layout = new html();
        $arrTipoDoc = $objEnlace->tipoDoc();
        $arrCiudad = $objEnlace->ciudades();
        $plantilla = $layout->render('./plantillas/formAdmin.html.php',
                array('param' => 'add_user', 'tipoDoc' => $arrTipoDoc, 'arrCiudad' => $arrCiudad));
        echo json_encode(array('plantilla' => $plantilla));
    }
    
    public function formAddUser(){
        $objEnlace = new consultasDB();
        $layout = new html();
        $arrTipoDoc = $objEnlace->tipoDoc();
	$arrTipoPer = $objEnlace->tipoPer();
        $arrCiudad = $objEnlace->ciudades();
        $roles = $objEnlace->roles();
        $plantilla = $layout->render('./plantillas/formOperativo.html.php',
                array('param' => 'add_cliente', 'tipoDoc' => $arrTipoDoc, 'tipoPer' => $arrTipoPer, 'roles' => $roles,
                    'arrCiudad' => $arrCiudad));
        echo json_encode(array('plantilla' => $plantilla));
    }
    
    public function userNew(){
        $objEnlace = new consultasDB();
        $ident = $_POST['identificacion'];
        $user = $objEnlace->validaUser($ident);
        if(count($user) > 0){
            echo json_encode(array('param' => 1,
                'msn' => 'La Cedula '. $ident . 'ya se encuentra en nuestros registros'));
        } else {
            $user = substr($_POST['p_nom'], 0, 1).substr($_POST['s_nom'], 0, 1).$_POST['p_apellido'];
            echo json_encode(array('param' => -1, 'user' => $user));
        }
    }
    
    public function userValidate(){
        $objEnlace = new consultasDB();
        $ident = $_POST['identificacion'];
        $user = $objEnlace->validaUser($ident);
        if(count($user) > 0){
            echo json_encode(array('param' => 1,
                'msn' => 'La Cedula '. $ident . ', Ya Existe!'));
        } else {
            echo json_encode(array('param' => 2,
                'msn' => 'OK'));
        }
    }
    
    public function addUser(){
        $objEnlace = new consultasDB();
        $result = $objEnlace->addUser($_POST);
        echo $result;
    }
    
    public function addProveedor(){
        $objEnlace = new consultasDB();
        $result = $objEnlace->addProveedor($_POST);
        echo $result;
    }
    
    public function formListUser(){
        $objEnlace = new consultasDB();
        $layout = new html();
        $allUser = $objEnlace->allUser();
        $plantilla = $layout->render('./plantillas/formAdmin.html.php',
                array('param' => 'list_user', 'users' => $allUser));
        echo json_encode(array('plantilla' => $plantilla));
    }
    
    public function listUser(){
        $objEnlace = new consultasDB();
        $layout = new html();
        $userData = $objEnlace->userData($_POST['ident_user']);
        $roles = $objEnlace->roles();
        $allEstatus = $objEnlace->allEstatus();
        $arrCiudad = $objEnlace->ciudades();
        $plantilla = $layout->render('./plantillas/formOperativo.html.php',
                array('param' => 'modal_user', 'userData' => $userData,
                    'roles' => $roles, 'allEstatus' => $allEstatus, 'arrCiudad' => $arrCiudad));
        echo json_encode(array('plantilla' => $plantilla));
    }
    
    public function editUser(){
        $objEnlace = new consultasDB();
        $result = $objEnlace->editUser($_POST);
        echo $result;
    }
    
    public function moduloOpertivo(){
        $layout = new html();
        $objEnlace = new consultasDB();
        $id_rol = explode("-", $_POST['rol_apertura']);
        $_SESSION['id_roles'] = $id_rol[0];
        $arrAcc = $objEnlace->accesos($_SESSION['id_roles']);
        if($_SESSION['id_roles'] == 1){
            echo $layout->render('./plantillas/moduloOperativo.html.php',
                    array('param' => $arrAcc));
        } else if($_SESSION['id_roles'] == 2){
            echo $layout->render('./plantillas/moduloOperativoCli.html.php');
        } else if($_SESSION['id_roles'] == 3){
            echo $layout->render('./plantillas/moduloOperativo.html.php',
                    array('param' => $arrAcc));
        }
    }
    
    public function plInfoCliente(){
        $layout = new html();
        $objEnlace = new consultasDB();
        $arrAcc = $objEnlace->accesos($_SESSION['id_roles']);
        $plantilla = $layout->render('./plantillas/formOperativo.html.php',
                array('param' => 'info_cliente', 'perms' => $arrAcc));
        echo json_encode(array('plantilla' => $plantilla));
    }
    
//    public function formInfoCliente(){
//        $layout = new html();
//        $objEnlace = new consultasDB();
//        $roles = $objEnlace->roles();
//        $arrTipoDoc = $objEnlace->tipoDoc();
//        $arrCiudad = $objEnlace->ciudades();
//        $plantilla = $layout->render('./plantillas/formOperativo.html.php',
//                array('param' => 'add_cliente', 'roles' => $roles, 
//                 'tipoDoc' => $arrTipoDoc, 'arrCiudad' => $arrCiudad));
//        echo json_encode(array('plantilla' => $plantilla));
//    }
    
    public function listPersona() {
        $objEnlace = new consultasDB();
        $layout = new html();
        $allUser = $objEnlace->allUser();
        $arrAcc = $objEnlace->accesos($_SESSION['id_roles']);
        $plantilla = $layout->render('./plantillas/formOperativo.html.php',
                array('param' => 'list_cliente', 'users' => $allUser, 'perms' => $arrAcc));
        echo json_encode(array('plantilla' => $plantilla));
    }
    
    
    public function plInfoProveedor(){
        $layout = new html();
        $objEnlace = new consultasDB();
        $arrAcc = $objEnlace->accesos($_SESSION['id_roles']);
        $plantilla = $layout->render('./plantillas/formOperativo.html.php',
                array('param' => 'info_proveedor', 'perms' => $arrAcc));
        echo json_encode(array('plantilla' => $plantilla));
    }
    
    public function formInfoProveedor(){
        $layout = new html();
        $plantilla = $layout->render('./plantillas/formOperativo.html.php',
                array('param' => 'add_proveedor'));
        echo json_encode(array('plantilla' => $plantilla));
    }
    
    public function listProveedor() {
        $objEnlace = new consultasDB();
        $layout = new html();
        $arrAcc = $objEnlace->accesos($_SESSION['id_roles']);
        $arrProvedor = $objEnlace->proveedorAll();
        $plantilla = $layout->render('./plantillas/formOperativo.html.php',
                array('param' => 'list_proveedor', 'proveedores' => $arrProvedor, 'perms' => $arrAcc));
        echo json_encode(array('plantilla' => $plantilla));
    }
    
    public function dataPeroveedor() {
        $objEnlace = new consultasDB();
        $layout = new html();
        $arrPro = $objEnlace->infoProveedor($_POST['id_proveedor']);
        $plantilla = $layout->render('./plantillas/formOperativo.html.php',
                array('param' => 'modal_proveedor', 'arrPro' => $arrPro));
        echo json_encode(array('plantilla' => $plantilla));
    }
    
    public function editProveedor(){
        $objEnlace = new consultasDB();
        $result = $objEnlace->editProveedor($_POST);
        echo $result;
    }
    
    public function plInfoAlmacen(){
        $layout = new html();
        $objEnlace = new consultasDB();
        $arrAcc = $objEnlace->accesos($_SESSION['id_roles']);
        if($_SESSION['id_roles'] == 1) {
            $plantilla = $layout->render('./plantillas/formOperativo.html.php',
                array('param' => 'info_almacen', 'perms' => $arrAcc));
            echo json_encode(array('plantilla' => $plantilla));
            
        } else if($_SESSION['id_roles'] == 2) {
            $plantilla = $layout->render('./plantillas/formOperativoCli.html.php',
                array('param' => 'info_almacen'));
            echo json_encode(array('plantilla' => $plantilla));
            
        } else if($_SESSION['id_roles'] == 3) {
            $plantilla = $layout->render('./plantillas/formOperativo.html.php',
                array('param' => 'info_almacen', 'perms' => $arrAcc));
            echo json_encode(array('plantilla' => $plantilla));
        }
    }
    
    public function formInfoAlmacen(){
        $objEnlace = new consultasDB();
        $layout = new html();
        $arrEstados = $objEnlace->estadoProductos();
        $arrCategoria = $objEnlace->categoriaProductos();
        $arrProveedor = $objEnlace->proveedores();
        $plantilla = $layout->render('./plantillas/formOperativo.html.php',
                array('param' => 'add_almacen', 'estados' => $arrEstados,
                    'categorias' => $arrCategoria, 'proveedores' => $arrProveedor));
        echo json_encode(array('plantilla' => $plantilla));
    }
    
    public function listProducto() {
        $objEnlace = new consultasDB();
        $layout = new html();
        $arrAcc = $objEnlace->accesos($_SESSION['id_roles']);
        $productosAll = $objEnlace->productosAll();
        if($_SESSION['id_roles'] == 1){
            $plantilla = $layout->render('./plantillas/formOperativo.html.php',
                array('param' => 'list_productos', 'productos' => $productosAll, 'perms' => $arrAcc));
            echo json_encode(array('plantilla' => $plantilla));
            
        } else if($_SESSION['id_roles'] == 2){
            $plantilla = $layout->render('./plantillas/formOperativoCli.html.php',
                array('param' => 'list_productos', 'productos' => $productosAll));
            echo json_encode(array('plantilla' => $plantilla));
            
        } else if($_SESSION['id_roles'] == 3){
            $plantilla = $layout->render('./plantillas/formOperativo.html.php',
                array('param' => 'list_productos', 'productos' => $productosAll, 'perms' => $arrAcc));
            echo json_encode(array('plantilla' => $plantilla));
        }
        
    }
    
    public function infoProducto(){
        $objEnlace = new consultasDB();
        $layout = new html();
        $arrData = $objEnlace->infoProducto($_POST['id_producto']);
        $arrEstados = $objEnlace->estadoProductos();
        $arrCategoria = $objEnlace->categoriaProductos();
        $arrProveedor = $objEnlace->proveedores();
        if($_SESSION['id_roles'] == 1){
        $plantilla = $layout->render('./plantillas/formOperativo.html.php',
                array('param' => 'modal_edit_producto', 'productos' => $arrData,
                    'estados' => $arrEstados, 'categorias' => $arrCategoria,
                    'proveedores' => $arrProveedor));
        echo json_encode(array('plantilla' => $plantilla));
        
        } else if($_SESSION['id_roles'] == 2){
            $plantilla = $layout->render('./plantillas/formOperativoCli.html.php',
                    array('param' => 'modal_edit_producto', 'productos' => $arrData,
                        'estados' => $arrEstados, 'categorias' => $arrCategoria,
                        'proveedores' => $arrProveedor));
            echo json_encode(array('plantilla' => $plantilla));    
            
        } else if($_SESSION['id_roles'] == 3){
            
        }
    }
    
    public function editProducto(){
        $objEnlace = new consultasDB();
        $result = $objEnlace->editProducto($_POST);
        echo $result;
    }
    
    public function addProducto(){
        $objEnlace = new consultasDB();
        $result = $objEnlace->addProducto($_POST);
        echo $result;
    }
    
    public function plantillaFactura() {
        $objEnlace = new consultasDB();
        $layout = new html();
        $arrData = $objEnlace->infoProducto($_POST['id_producto']);
        $id_fac = $objEnlace->id_fac();
        
        $forma_pago = $objEnlace->formaPago();
        $empresa = $objEnlace->empresa();
        if($_SESSION['id_roles'] == 1 || $_SESSION['id_roles'] == 3){
            $arrCliente = $objEnlace->infoCliente();
            $plantilla = $layout->render('./plantillas/formOperativo.html.php',
                    array('param' => 'modal_factura', 'productos' => $arrData,
                        'clientes' => $arrCliente, 'id_factura' => $id_fac,
                        'forma_pago' => $forma_pago, 'empresa' => $empresa));
            echo json_encode(array('plantilla' => $plantilla));
        } else if($_SESSION['id_roles'] == 2){
            $arrCliente = $objEnlace->userData($_SESSION['doc']);
            $plantilla = $layout->render('./plantillas/formOperativoCli.html.php',
                    array('param' => 'modal_factura', 'productos' => $arrData,
                        'clientes' => $arrCliente, 'id_factura' => $id_fac,
                        'forma_pago' => $forma_pago, 'empresa' => $empresa));
            echo json_encode(array('plantilla' => $plantilla));
        }
    }
    public function modalFacturaDetalle() {
        $objEnlace = new consultasDB();
        $layout = new html();
        $dato = explode("-", $_POST['numero_documento']);
        $arrData = $objEnlace->productoFactura($dato[0], $dato[1]);
        $arrCliente = $objEnlace->userData($dato[0]);
        $empresa = $objEnlace->empresa();
        $plantilla = $layout->render('./plantillas/formOperativoCli.html.php',
                array('param' => 'modal_factura_detalle', 'productos' => $arrData,
                    'clientes' => $arrCliente, 'empresa' => $empresa));
        echo json_encode(array('plantilla' => $plantilla));
    }
    
    public function productoInfo() {
        $objEnlace = new consultasDB();
        $arrData = $objEnlace->infoProducto($_POST['id_producto']);
        echo json_encode(array('pro' => $arrData[0]));
    }
    
    public function ventaFactura() {
        $objEnlace = new consultasDB();
        $result = $objEnlace->ventaFac($_POST);
        $id_fac = $objEnlace->id_fac();
//        $objEnlace->factura_persona($id_fac[0]['id_factura'], $_POST['numero_documento']);
        $i = 0;
        foreach($_POST['id_producto'] as $pro) {
            $objEnlace->factura_producto($id_fac[0]['id_factura'], $_POST['numero_documento'], $pro, $_POST['cantidad'][$i],
                    $_POST['pre'][$i], $_POST['iv'][$i], $_POST['tot'][$i], $_POST['forma_pago']);
            $i++;
        }
        echo $result;
    }
    
    public function infoFactura() {
        $objEnlace = new consultasDB();
        $layout = new html();
        $estadoFac = $objEnlace->estadoFac();
        if($_SESSION['id_roles'] == 1){
            $result = $objEnlace->infoFac();
        } else if($_SESSION['id_roles'] == 2){
            $result = $objEnlace->infoFacCli($_SESSION['doc']);
        } else if($_SESSION['id_roles'] == 3){
            $result = $objEnlace->infoFac();
        }
        $plantilla = $layout->render('./plantillas/formOperativo.html.php',
                array('param' => 'list_factura', 'arrData' => $result, 'estadoFac' => $estadoFac));
        echo json_encode(array('plantilla' => $plantilla));
    }
    
    public function busquedaCli(){
        $objEnlace = new consultasDB();
        $arrCliente = $objEnlace->userData($_POST['numero_documento']);
        $layout = new html();
        $plantilla = $layout->render('./plantillas/formOperativo.html.php',
                array('param' => 'crear_cliente', 'arrCliente' => $arrCliente));
            echo json_encode(array('plantilla' => $plantilla));
    }
    
    public function destrucSesion() {
        $result = session_destroy();
        echo $result;
    }
    
    public function formReportes(){
        $layout = new html();
        $plantilla = $layout->render('./plantillas/formOperativo.html.php',
                array('param' => 'plantilla_reportes'));
            echo json_encode(array('plantilla' => $plantilla));
    }
    
    public function infoAlmacen(){
        $objEnlace = new consultasDB();
        $arrProductos = $objEnlace->productosAll();
        $ruta = "./informes_tmp/";
        $archivo = "informe_almacen.xls";
        $fp = fopen($ruta.$archivo, "w");
        $cabecera = "Descripcion\trazon_social\tnombre_categoria\tcantidad\tnombre_estado_producto\t"
            ."precio_costo\tprecio_venta\tiva\tporcentaje_descuento\tpeso\tdimension\r";
        fputs($fp, $cabecera);
        foreach ($arrProductos as $dt){
            $contenido = $dt['descripcion']. "\t";
            $contenido.= $dt['razon_social']. "\t";
            $contenido.= $dt['nombre_categoria']. "\t";
            $contenido.= $dt['cantidad']. "\t";
            $contenido.= $dt['nombre_estado_producto']. "\t";
            $contenido.= $dt['precio_costo']. "\t";
            $contenido.= $dt['precio_venta']. "\t";
            $contenido.= $dt['iva']. "\t";
            $contenido.= $dt['porcentaje_descuento']. "\t";
            $contenido.= $dt['peso']. "\t";
            $contenido.= $dt['dimension']. "\r";
            fputs($fp, $contenido);
        }
        fclose($fp);
        echo json_encode(array('url' => $ruta, 'file' => $archivo));
    }
    
    public function informeFactura(){
        $objEnlace = new consultasDB();
        $arrFac = $objEnlace->infoFac();
        $ruta = "./informes_tmp/";
        $archivo = "informe_facturacion.xls";
        $fp = fopen($ruta.$archivo, "w");
        $cabecera = "Id Factura\tCliente\tFecha\tProducto\tCantidad total\tValor venta\t"
            ."Iva\tValor Total\tForma pago\tEstado Factura\r";
        fputs($fp, $cabecera);
        foreach ($arrFac as $dt){
            $arrFacDet = $objEnlace->productoFactura($dt['cliente'], $dt['id_factura']);
            foreach($arrFacDet as $data){
                $contenido = $data['id_factura']. "\t";
                $contenido.= $data['cliente']. "\t";
                $contenido.= "\t";
                $contenido.= $data['descripcion']. "\t";
                $contenido.= $data['cantidad']. "\t";
                $contenido.= $data['precio_venta']. "\t";
                $contenido.= $data['iva']. "\t";
                $contenido.= $data['sub_total']. "\t";
                $contenido.= "\t";
                $contenido.= "\r";
                fputs($fp, $contenido);
            }
                $contenido = $dt['id_factura']. "\t";
                $contenido.= $dt['cliente']. "\t";
                $contenido.= $dt['fecha']. "\t";
                $contenido.= "\t";
                $contenido.= $dt['cantidad']. "\t";
                $contenido.= $dt['valor_venta']. "\t";
                $contenido.= $dt['iva']. "\t";
                $contenido.= $dt['valor_total']. "\t";
                $contenido.= $dt['nombre_forma_pago']. "\t";
                $contenido.= $dt['nombre_estado_factura']. "\r";
                fputs($fp, $contenido);
        }
        fclose($fp);
        echo json_encode(array('url' => $ruta, 'file' => $archivo));
    }
    
    public function crearPdf(){
        $pdf = new FPDF();
        $factura = new facturaPDF($_GET, $pdf);
        $factura->facPDF();
    }
    
    public function cambioEstadoFac(){
        $objEnlace = new consultasDB();
        $result = $objEnlace->cambioEstadoFac($_POST['datos']);
        echo $result;
    }
    
    public function construc(){
        $layout = new html();
        $plantilla = $layout->render('./plantillas/formOperativoCli.html.php',
                array('param' => 'construc'));
            echo json_encode(array('plantilla' => $plantilla));
    }
}
