# Welcome to the document wiki!

**right: commandName="product"**

**wrong: commandName="Product"**

## Jsp page:
```html
<form:form commandName="product" action="save-product" method="post" enctype="multipart/form-data">
        <fieldset>
            <legend>Add a product</legend>
            <p>
                <label id="name" for="name">Product Name: </label>
                <form:input id="name" path="name" cssErrorClass="error" />
                <form:errors path="name" cssClass="error" />
            </p>
            <p>
                <label id="description" for="description">Description: </label>
                <form:input id="description" path="description" />
            </p>
            <p>
                <label id="images" for="images">Product Images: </label>
                <input type="file" name="images" multiple="multiple"/>
            </p>
            <p id="buttons">
                <input id="reset" type="reset" tabindex="4">
                <input id="submit" ```type="submit" tabindex="5" value="Add Product">
            </p>
        </fieldset>
    </form:form>
```

## Bean
```java
public class Product implements Serializable
{
    private static final long serialVersionUID = 74458L;
 
    @NotNull
    @Size(min=1, max=10)
    private String name;
    private String description;
 
    private List<MultipartFile> images;
     
    public String getName() {
        return name;
    }
    public void setName(String name) {
        this.name = name;
    }
    public String getDescription() {
        return description;
    }
    public void setDescription(String description) {
        this.description = description;
    }
    public List<MultipartFile> getImages() {
        return images;
    }
    public void setImages(List<MultipartFile> images) {
        this.images = images;
    }
}

```