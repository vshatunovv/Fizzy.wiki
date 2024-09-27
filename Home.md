# 1. Búsqueda de productos por nombre
•	Descripción: Esta funcionalidad permite a los usuarios buscar productos por su nombre. El usuario ingresa un término en la barra de búsqueda, y 
        se muestran los productos que coinciden con el término de búsqueda.
•	Archivo: products/views.py
•	Línea de código: 21
•	Codigo:
@login_required
def lista_productos(request):
    query = request.GET.get('q')
    if query:
        productos = Product.objects.filter(name__icontains=query)
    else:
        productos = Product.objects.all()
    return render(request, 'users/product_list.html', {'productos': productos})

# 2. Ver los top 3 productos más vendidos
•	Descripción: Muestra los 3 productos más vendidos, ordenados de mayor a menor cantidad de ventas. Esta funcionalidad es útil para que los usuarios vean cuáles son los productos más populares.
•	Archivo: products/views.py
•	Línea de código: 35
•	Código:
@login_required
def top_productos_vendidos(request):
    productos = Product.objects.order_by('-ventas')[:3]
    return render(request, 'users/top_productos.html', {'productos': productos})

# 3. Ver los top 4 productos más comentados (con más reviews)
•	Descripción: Esta funcionalidad muestra los 4 productos con más comentarios (reviews), lo que permite a los usuarios ver los productos que han generado más interacción.
•	Archivo: products/views.py
•	Línea de código: 41
•	Código:
@login_required
def productos_mas_comentados(request):
    productos = Product.objects.annotate(num_reviews=Count('reviews')).order_by('-num_reviews')[:4]
    return render(request, 'users/top_comentados.html', {'productos': productos})

# 4. Generar factura en PDF
•	Descripción: Esta funcionalidad permite generar una factura en formato PDF para una orden específica. Incluye la lista de productos, cantidades, precios y el total a pagar.
•	Archivo: orders/views.py
•	Línea de código: 15
•	Código:
@login_required
def generar_factura_pdf(request, order_id):
    order = get_object_or_404(Order, id=order_id)

    # Permitir acceso solo si el usuario es el propietario de la orden o si es superusuario
    if request.user != order.user and not request.user.is_superuser:
        return HttpResponse("No tienes permiso para ver esta factura.", status=403)

    # Obtener los items de la orden
    order_items = order.order_items.all()

    # Cargar el template de la factura
    template = get_template('orders/factura.html')
    context = {
        'order': order,
        'order_items': order_items,
    }
    
    html = template.render(context)
    response = HttpResponse(content_type='application/pdf')
    response['Content-Disposition'] = f'attachment; filename="factura_{order.id}.pdf"'

    pisa_status = pisa.CreatePDF(html, dest=response)

    if pisa_status.err:
        return HttpResponse(f'Error al generar el PDF: {pisa_status.err}')

    return response

