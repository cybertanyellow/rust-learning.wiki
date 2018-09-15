Welcome to the rust-learning wiki!

# ref and &
The ref in the pattern is needed so error is not moved into the guard condition but is merely referenced by it. The reason you use ref to create a reference in a pattern instead of & will be covered in detail in Chapter 18. In short, in the context of a pattern, & matches a reference and gives you its value, but ref matches a value and gives you a reference to it.

`
  use std::fs::File;
  use std::io::ErrorKind;
  
  fn main() {
    let f = File::open("hello.txt");
  
    let f = match f {
        Ok(file) => file,
        Err(ref error) if error.kind() == ErrorKind::NotFound => {
            match File::create("hello.txt") {
                Ok(fc) => fc,
                Err(e) => {
                    panic!(
                        "Tried to create file but there was a problem: {:?}",
                        e
                    )
                },
            }
        },
        Err(error) => {
            panic!(
                "There was a problem opening the file: {:?}",
                error
            )
        },
    };
 }
``