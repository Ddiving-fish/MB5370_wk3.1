#library
library(tidyverse)
library(readxl)

#Housekeeping
rm(list = ls())
#put data
index <- read_csv("data/mortality_orcal.csv")

whale <- index |>
  ggplot(aes(x = year)) +
  geom_line(aes(y = mortality_northern, colour = "Northern residents")) +
  geom_line(aes(y = mortality_southern, colour = "Southern residents")) +
  geom_point(aes(y = mortality_northern, colour = "Northern residents")) +
  geom_point(aes(y = mortality_southern, colour = "Southern residents")) +
  geom_hline(yintercept = 1, linetype = "dashed") +
  theme_minimal() +
  theme(legend.position = "bottom") +
  labs(
    x = "Year",
    y = "Orca mortality index",
    colour = NULL
  )

whale

chinook <- index |>
  ggplot(aes(x = year, y = abudance)) +
  geom_line(colour = "darkgreen") +
  geom_point(colour = "darkgreen") +
  geom_hline(yintercept = 1, linetype = "dashed") +
  theme_minimal() +
  labs(
    x = "Year",
    y = "Salmon abundance index"
  )

chinook

library(grid)

grid.newpage()

pushViewport(viewport(layout = grid.layout(2, 1)))

print(whale, vp = viewport(layout.pos.row = 1))
print(chinook, vp = viewport(layout.pos.row = 2))