# Swiftでのポインタの取り扱い方

## UnsafePointer/UnsafeMutablePointer
Swiftでポインタを表現する場合、UnsafePointerを使用する。
UnsafePointer<Int>はC言語でいうとconst Int*と同じ意味。
また、ポインタの値を変更したい場合、UnsafeMutablePointerを使用する。
UnsafeMutablePointer<Int>はC言語でいうとInt*と同じ意味。

## UnsafeBufferPointer/UnsafeMutableBufferPointer
配列のポインタを表現したい場合はUnsafeBufferPointerを使用する。
「UnsafeBufferPointer<Int32> a」はC言語でいうと「const Int　*a[]」と同じ意味。

