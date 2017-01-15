
### Testing
`every?`, `not-every?`, `some?`, `not-any`
```clojure
(every? number? [1 2 3 :four])        ; false
(some nil? [1 2 nil])                 ; true
(not-every? odd? [1 3 5])             ; false
(not-any? number? [:one :two :three]) ; true
```