## erasable

- v1.0.0: soundness fix in requirements for `Erasable::unerase` added in v1.1.0, not listed in v1.0.0.

## rc-borrow

## rc-box

## ptr-union

- v1.0.0: not minimal-versions correct. v1.0.1 fixes this with a bump to the `paste` dependency.

## slice-dst

- v1.0.0: previously caused UB when allocating for a zero sized layout. Fixed in v1.1.0.