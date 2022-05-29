### sqlc로 쿼리문 인터페이스 생성
```bash
type Querier interface {
    AddAccountBalance(ctx context.Context, arg AddAccountBalanceParams) (Account, error)
    CreateAccount(ctx context.Context, arg CreateAccountParams) (Account, error)
    CreateEntry(ctx context.Context, arg CreateEntryParams) (Entry, error)
    CreateTransfer(ctx context.Context, arg CreateTransferParams) (Transfer, error)
    DeleteAccount(ctx context.Context, id int64) error
    GetAccount(ctx context.Context, id int64) (Account, error)
    GetAccountForUpdate(ctx context.Context, id int64) (Account, error)
    GetEntry(ctx context.Context, id int64) (Entry, error)
    GetTransfer(ctx context.Context, id int64) (Transfer, error)
    ListAccounts(ctx context.Context, arg ListAccountsParams) ([]Account, error)
    ListEntries(ctx context.Context, arg ListEntriesParams) ([]Entry, error)
    ListTransfers(ctx context.Context, arg ListTransfersParams) ([]Transfer, error)
    UpdateAccount(ctx context.Context, arg UpdateAccountParams) (Account, error)
}
```
sqlc의 emit_interface=true를 통해 query의 account.go, transfer.sql, entry.sql의 인터페이스를 생성.


### mockgen으로 기본함수생성
```bash
type Store interface {
	Querier // 인터페이스
	TransferTx(ctx context.Context, arg TransferTxParams) (TransferTxResult, error)
}
```
이후 simplebank/ghkdqhrbals/db/sqlc/store.go에 Store 인터페이스 정의
이 인터페이스는 의존성을 제거한 db테스트에 사용



```bash
mockgen -destination db/mock/store.go github.com/ghkdqhrbals/simplebank/db/sqlc Store
```
mockgen을 통해 앞서 정의한 Store 인터페이스를 받아오고, 가상으로 실행하는 함수를 자동으로 정의.


### mock DB
```bash
func (server *Server) getAccount(ctx *gin.Context) {
	~
	account, err := server.store.GetAccount(ctx, req.ID)
	~
}
type Querier interface {
	~
	GetAccount(ctx context.Context, id int64) (Accounts, error)
	~
}
```
store의 GetAccount는 다음과 같음. 즉, Accounts 구조와 에러를 반환.

```bash
func (q *Queries) GetAccount(ctx context.Context, id int64) (Accounts, error) {
	row := q.db.QueryRowContext(ctx, getAccount, id)
	var i Accounts
	err := row.Scan(
		&i.ID,
		&i.Owner,
		&i.Balance,
		&i.Currency,
		&i.CreatedAt,
	)
	return i, err
}
```



### Unit Test
```bash
{
    name:      "OK",
    accountID: account.ID,
    buildStubs: func(store *mockdb.MockStore) {
        store.EXPECT().
            // mock으로 테스트할 function 이름.
            //
            GetAccount(gomock.Any(), gomock.Eq(account.ID)). // account.ID를 argument로 받는 store.GetAccount함수가 call 되길 예상함.
            Times(1).                                        // 위의 함수가 call 되는 횟수 예상
            Return(account, nil)                             // test function의 return 값 예상, 실제 GetAccount에서 account.ID로 검색했을 때 account구조체와 nil에러를 반환받기를 원함.
    },
    checkResponse: func(t *testing.T, recorder *httptest.ResponseRecorder) {
        require.Equal(t, http.StatusOK, recorder.Code)
        requireBodyMatchAccount(t, recorder.Body, account)
    },

},
```


```bash
go test -run "path/function name" -v(detaily describe) -cover(coverage) //test
```




### FYI

mock은 전체 테스트: coverage = 100% && 행동 관찰

stubs는 특정 기능부분 테스트: coverage <= 100% && 상태 관찰

의미는 이러하지만 사실 이 두 가지 테스트 방법은 따로 구분되지 않음.
ex) mock 또한 < 100% 가능