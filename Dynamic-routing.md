
# 🔌 Dynamic routing in node.js 🔌

In node.js apps, there are couple of ways to pass data from one route to another:

1) HTML `form` _action_ to pass (optionally hidden) input data and move from a page to another

```
<form action="/cart" method="post">
    <button class="btn" type="submit">Add to Cart</button>
    <input type="hidden" name="productId" value="<%= product.id %>">
</form>
```

2) Dynamic paths `/:id`

```
router.get('/edit-product/:productId', adminController.getEditProduct);
```

3) URL Query params `?edit=true`:

```
<a href="/admin/edit-product/<%= product.id %>?edit=true">Click</a>
```
