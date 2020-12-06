## 📄 Pagination on client side
You can store page number as url query param so that you can easily for example share the link with others
````
/products?page=2
````

In view, you can add page numbers logic to show how many pages there are and which page is active
````
<section class="pagination">
  <% for(let i=1; i <= lastPage; i++) { %>
  <a href="?page=<%= i %>" class="<%= currentPage === i ? 'active' : ''%>"
    ><%= i %></a
  >
  <% } %>
</section>

````
## 🍃 Paginating data in Mongoose
In large application it is not convenient to load all available products in the store at once. For this purpose mongooose has specific functions to retrieve only a chunk of data at a time:

- `Product.find().skip(n)` skips first n prooducts
- `Product.find().limit(n)` returns max n products on a page
- `Product.find().countDocuments()` is fast way to get total count of docs in db

full example
````
ITEMS_PER_PAGE = 2

exports.getIndex = async (req, res, next) => {

  // a unary "+" operator yields a numeric expression
  const page = +req.query.page || 1;

  try {
    const totalNumberOfProducts = await Product.find().countDocuments();
    const products = await Product.find()
      .skip((page - 1) * ITEMS_PER_PAGE)
      .limit(ITEMS_PER_PAGE);
    res.render("shop/index", {
      prods: products,
      pageTitle: "Shop",
      path: "/",
      currentPage: page,
      hasNextPage: ITEMS_PER_PAGE * page < totalNumberOfProducts,
      hasPreviousPage: page > 1,
      nextPage: page + 1,
      previousPage: page - 1,
      lastPage: Math.ceil(totalNumberOfProducts / ITEMS_PER_PAGE)
    });
  } catch (err) {
    const error = new Error(err);
    error.httpStatusCode = 500;
    return next(error);
  }
};
````

## 🐬 Paginating data in SQL
In SQL corresponding operators to implement pagination are `LIMIT` and `OFFSET`

In sequelize for example this looks like this:
````
Project.findAll({ offset: 5, limit: 5 });
````

See details at [official documentation](https://sequelize.org/master/manual/model-querying-basics.html#limits-and-pagination)