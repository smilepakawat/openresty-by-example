# The Simple OpenResty

## Usage

```sh
docker build -t my-openresty:simple . && docker run -it --rm -d -p 8080:80 my-openresty:simple --name simple-openresty
```

```sh
curl localhost:8080/greeting
```

