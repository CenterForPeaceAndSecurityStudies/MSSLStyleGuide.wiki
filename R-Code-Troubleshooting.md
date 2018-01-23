

### Googlesheets "too many requests"
If some function that has multiple googlesheets pulls returns the error "too many requests", one solution is to add a pause such as ```sys.sleep(7)```. (solution via [googlesheets github](https://github.com/jennybc/googlesheets/issues/214))
