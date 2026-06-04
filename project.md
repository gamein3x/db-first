## Diagramma concettuale

1. brands --< models
2. models ---< vehicles
3. vehicles --< vehicles_damages >-- damages

## Brands

| `id` | BIGINT | UNSIGNED, AUTO_INCREMENT | PRIMARY KEY | Identificativo univoco |
| `name` | VARCHAR(50) | NOT NULL | UNIQUE | Nome della marca |

## Models

| `id` | BIGINT | UNSIGNED, AUTO_INCREMENT | PRIMARY KEY | |
| `brand_id` | INT | UNSIGNED, NOT NULL | INDEX, FOREIGN KEY | Riferimento a `marche(id)` |
| `name` | VARCHAR(50) | NOT NULL | | |

## Vehicles

| `id` | BIGINT | UNSIGNED, AUTO_INCREMENT | PRIMARY KEY | |
| `model_id` | INT | UNSIGNED, NOT NULL | INDEX, FOREIGN KEY | Riferimento a `modelli(id)` |
| `license_plate` | VARCHAR(10) | NULL | UNIQUE | |
| `year_of_enrollment` | SMALLINT | UNSIGNED, NOT NULL | INDEX | |
| `km_counter` | INT | UNSIGNED, NOT NULL | INDEX | |
| `price` | DECIMAL(10,2) | UNSIGNED, NOT NULL | INDEX | |
| `fuel_type` | ENUM('Benzina', 'Diesel', 'GPL', 'Metano', 'Ibrida', 'Elettrica') | NOT NULL | INDEX | |
| `color` | VARCHAR(30) | NOT NULL | | |
| `n_of_doors` | TINYINT | UNSIGNED, NOT NULL | | Es. 3, 5 |
| `n_of_seats` | TINYINT | UNSIGNED, NOT NULL | | Es. 2, 4, 5, 7 |
| `description` | TEXT | NULL | | |

## Damages

| `id` | BIGINT | UNSIGNED, AUTO_INCREMENT | PRIMARY KEY | |
| `dmg_status` | ENUM('Severo', 'Moderato', 'Buono', 'Ottimo') | NOT NULL, DEFAULT 'Ottimo' | | |

## Vehicles_Damages

| `vehicle_id` |INT | UNSIGNED, NOT NULL | PRIMARY KEY, FOREIGN KEY | Riferimento a `veicoli(id)` |
`damage_id` | INT | UNSIGNED, NOT NULL | PRIMARY KEY, FOREIGN KEY | Riferimento a `optional(id)` |