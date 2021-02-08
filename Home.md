# Workshop 01 :: [Circular Buffer](https://en.wikipedia.org/wiki/Circular_buffer)

## Class = CircularBuffer
## Methods ? Function ?
* User view
  + create() // default size = 10
  + create(int size): void
  + write(String input): void // FullBufferException
  + read() : String  // EmptyBufferException
  + getSize() : int
  + isEmpty() : boolean
  + isFull() : boolean
* Developer view
  + writePointer
  + readPointer
