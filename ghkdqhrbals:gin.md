### Microservices 제어흐름
Request -> Route Parser -> [Optional Middleware] -> Route Handler -> [Optional Middleware] -> Response
### Gin router 생성
```bash
router := gin.Default() // router 생성

// router.[GET or POST or etc](url string,HANDLER)
// Route handler 정의
router.GET("/accounts/:id",server.getAccount)
```
localhost:8080/accounts/'id'로 GET이 들어오면 server의 getAccount를 실행하여라.


```bash
type getAccountRequest struct {
	ID int64 `uri:"id" binding:"required,min=1"`
}
```

getAccount가 http로 오면 서버에서 다음과 같은 형식에 저장할 것이라고 명시

ID는 1이상이고, 비어서는 안되며, ctx.ShouldBindUri을 사용하여 req에 저장할 것이기에 uri: 명시


```bash
func (server *Server) getAccount(ctx *gin.Context) {
	var req getAccountRequest
	if err := ctx.ShouldBindUri(&req); err != nil {
		ctx.JSON(http.StatusBadRequest, errorResponse(err))
		return
	}
	account, err := server.store.GetAccount(ctx, req.ID)
	if err != nil {
		if err == sql.ErrNoRows {
			ctx.JSON(http.StatusNotFound, errorResponse(err))
			return
		}
		ctx.JSON(http.StatusInternalServerError, errorResponse(err))
		return
	}
	ctx.JSON(http.StatusOK, account)
}
```
Unmarshelling(gin에서 지원) => ShouldBindUri
req에 uri형식으로 오면 저장됨.

server의 getAccount는







* [Basic validation in Golang](https://blog.logrocket.com/gin-binding-in-go-a-tutorial-with-examples/#basic-validation-using-gin)
* [Writing custom validation with reflection Module in Golang](https://pkg.go.dev/github.com/go-playground/validator/v10#section-readme)