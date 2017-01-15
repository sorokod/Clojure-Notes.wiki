
### Testing
`every?`, `not-every?`, `some?`, `not-any`
```clojure
(every? number? [1 2 3 :four])        ; false
(some nil? [1 2 nil])                 ; true
(not-every? odd? [1 3 5])             ; false
(not-any? number? [:one :two :three]) ; true
```
### Modifying
```clojure
; ### filter

(def numbers [1 2 3 4])
(filter #(< % 3) numbers) ; (1 2)

; ### map
(map #(* % %) numbers)    ; (1 4 9 16)
```
### List comprehension
