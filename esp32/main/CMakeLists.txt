idf_component_register(
    SRCS "hello_world_main.c"
    INCLUDE_DIRS "."
    REQUIRES esp_wifi esp_event esp_netif nvs_flash mqtt esp_timer lwip
    EMBED_TXTFILES "ca.crt"
)
