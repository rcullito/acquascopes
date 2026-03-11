# Chapter 2

```aquascope,interpreter

use std::collections::HashMap;
use std::hash::Hash;
use std::{fs, path::Path};
use std::io;

pub fn read_to_string<P: AsRef<Path>>(_path: P) -> io::Result<String> {
    Ok("mocked contents".to_string())
}

#fn main() {

  #[derive(Debug)]
  struct AssetEndPointRequest<'a> {
        file_name: &'a str,
        file_hash: String,
    }

    fn obliviate<'b, P>(path: &'b P) -> Result<AssetEndPointRequest<'b>, String>
    where
        P: AsRef<Path> + AsRef<str>,
    {
        let contents = read_to_string(path)
            .expect(&format!("expected to read: {}", AsRef::<str>::as_ref(path)));

        Ok(AssetEndPointRequest {
            file_name: path.as_ref(),
            file_hash: contents,
        })
    }

    let s = String::from("howdy");

    let res = obliviate(&s).unwrap();

   
    let placeholder = res.file_name;
#}
```
