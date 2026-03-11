# Chapter 1

```aquascope,interpreter

use std::collections::HashMap;
use std::hash::Hash;
use std::{fs, path::Path};


#fn main() {

struct AssetEndPointRequest {
    file_name: String,
    file_hash: String,
}

fn obliviate<P>(path: P) -> Result<AssetEndPointRequest, String>
where
    P: AsRef<Path> + Into<String> + Clone

    {

        //let contents = fs::read_to_string(&path).unwrap();

        Ok(AssetEndPointRequest {

            file_name: path.clone().into(),
            file_hash: path.clone().into()  //contents
        })
    }


let s = String::from("howdy");

let res = obliviate(s);


#}
```
