# Use the official OpenResty Alpine image
FROM openresty/openresty:alpine

# Replace default configuration
COPY conf/nginx.conf /usr/local/openresty/nginx/conf/nginx.conf

# Expose port 80
EXPOSE 80

# Command to run OpenResty
CMD ["openresty", "-g", "daemon off;"]
