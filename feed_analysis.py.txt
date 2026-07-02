print("=== BROILER FEED THEFT & PERFORMANCE ANALYSIS ===")

# Standard values (Ross/Cobb type example)
standards = {
    1: {"weight": 0.055, "feed": 0.015, "fcr": 0.10},
    2: {"weight": 0.075, "feed": 0.033, "fcr": 0.18},
    3: {"weight": 0.094, "feed": 0.053, "fcr": 0.25},
    4: {"weight": 0.120, "feed": 0.076, "fcr": 0.36},
    5: {"weight": 0.146, "feed": 0.102, "fcr": 0.50},
    6: {"weight": 0.176, "feed": 0.132, "fcr": 0.65},
    7: {"weight": 0.210, "feed": 0.165, "fcr": 0.79},
    8: {"weight": 0.240, "feed": 0.202, "fcr": 0.89},
    9: {"weight": 0.270, "feed": 0.243, "fcr": 0.91},
    10: {"weight": 0.310, "feed": 0.288, "fcr": 0.93},
    11: {"weight": 0.350, "feed": 0.337, "fcr": 0.95},
    12: {"weight": 0.400, "feed": 0.391, "fcr": 0.97},
    13: {"weight": 0.440, "feed": 0.450, "fcr": 1.99},
    14: {"weight": 0.510, "feed": 0.515, "fcr": 1.01},
    15: {"weight": 0.560, "feed": 0.585, "fcr": 1.03},
    16: {"weight": 0.620, "feed": 0.660, "fcr": 1.05},
    17: {"weight": 0.680, "feed": 0.740, "fcr": 1.07},
    18: {"weight": 0.750, "feed": 0.826, "fcr": 1.09},
    19: {"weight": 0.820, "feed": 0.919, "fcr": 1.11},
    20: {"weight": 0.900, "feed": 1.018, "fcr": 1.13},
    21: {"weight": 0.990, "feed": 1.125, "fcr": 1.14},
    22: {"weight": 1.100, "feed": 1.237, "fcr": 1.15},
    23: {"weight": 1.180, "feed": 1.355, "fcr": 1.17},
    24: {"weight": 1.270, "feed": 1.479, "fcr": 1.19},
    25: {"weight": 1.360, "feed": 1.609, "fcr": 1.21},
    26: {"weight": 1.450, "feed": 1.744, "fcr": 1.23},
    27: {"weight": 1.530, "feed": 1.885, "fcr": 1.25},
    28: {"weight": 1.610, "feed": 2.033, "fcr": 1.26},
    29: {"weight": 1.690, "feed": 2.187, "fcr": 1.28},
    30: {"weight": 1.780, "feed": 2.345, "fcr": 1.30},
    31: {"weight": 1.860, "feed": 2.506, "fcr": 1.32},
    32: {"weight": 1.970, "feed": 2.671, "fcr": 1.34},
    33: {"weight": 2.060, "feed": 2.839, "fcr": 1.36},
    34: {"weight": 2.160, "feed": 3.011, "fcr": 1.38},
    35: {"weight": 2.260, "feed": 3.187, "fcr": 1.41},
    36: {"weight": 2.350, "feed": 3.368, "fcr": 1.45},
    37: {"weight": 2.440, "feed": 3.554, "fcr": 1.47},
    38: {"weight": 2.540, "feed": 3.746, "fcr": 1.49},
    39: {"weight": 2.640, "feed": 3.943, "fcr": 1.50},
    40: {"weight": 2.740, "feed": 4.146, "fcr": 1.52},
    41: {"weight": 2.840, "feed": 4.354, "fcr": 1.53},
    42: {"weight": 2.950, "feed": 4.567, "fcr": 1.55}
}

# ==========================
# INPUTS
# ==========================

age = int(input("Bird age (days): "))
birds_placed = int(input("Birds placed: "))
birds_alive = int(input("Birds alive: "))

avg_live_weight = float(input("Average live bird weight (kg): "))
avg_dead_weight = float(input("Average dead bird weight (kg): "))

feed_received = float(input("Total feed received (kg): "))
feed_stock = float(input("Current feed stock (kg): "))



# ==========================
# CALCULATIONS
# ==========================

nearest_age = min(standards.keys(), key=lambda x: abs(x - age))
std = standards[nearest_age]

mortality = birds_placed - birds_alive

# Mortality %
if birds_placed > 0:
    mortality_percent = (mortality / birds_placed) * 100
else:
    mortality_percent = 0

# Assumption:
# 1% mortality = 1% weight loss
weight_loss_percent = mortality_percent

feed_consumed = feed_received - feed_stock

live_weight = birds_alive * avg_live_weight
dead_weight = mortality * avg_dead_weight

total_weight_produced = live_weight + dead_weight

# Mortality-adjusted weight
mortality_weight_loss = (
    total_weight_produced * weight_loss_percent / 100
)

adjusted_weight_produced = (
    total_weight_produced - mortality_weight_loss
)

if adjusted_weight_produced > 0:
    actual_fcr = feed_consumed / adjusted_weight_produced
else:
    actual_fcr = 0

standard_feed_per_bird = std["feed"]
standard_weight_per_bird = std["weight"]
standard_fcr = std["fcr"]

expected_feed = birds_placed * standard_feed_per_bird
feed_variance = feed_consumed - expected_feed

expected_weight = birds_alive * standard_weight_per_bird
weight_variance = adjusted_weight_produced - expected_weight


# ==========================
# FEED THEFT ANALYSIS
# ==========================

expected_weight_from_feed = feed_consumed / standard_fcr

expected_feed_for_actual_weight = (
    adjusted_weight_produced * standard_fcr
)

# Weight difference
weight_difference = (
    adjusted_weight_produced - expected_weight_from_feed
)

# Feed difference
feed_difference = (
    expected_feed_for_actual_weight - feed_consumed
)

# ==========================
# REPORT
# ==========================

print("\n" + "=" * 60)
print("BROILER PERFORMANCE & FEED ANALYSIS")
print("=" * 60)

print(f"Age                     : {age} days")
print(f"Nearest Standard Age    : {nearest_age} days")

print(f"\nBirds Placed            : {birds_placed}")
print(f"Birds Alive             : {birds_alive}")
print(f"Mortality               : {mortality}")
print(f"Mortality %             : {mortality_percent:.2f}%")
print(f"Weight Loss %           : {weight_loss_percent:.2f}%")
print(f"\nActual Avg Weight       : {avg_live_weight:.3f} kg")
print(f"Standard Avg Weight     : {standard_weight_per_bird:.3f} kg")

print(f"\nLive Weight Produced    : {live_weight:.2f} kg")
print(f"Dead Weight Produced    : {dead_weight:.2f} kg")
print(f"Total Weight Produced   : {total_weight_produced:.2f} kg")
print(f"Mortality Weight Loss   : {mortality_weight_loss:.2f} kg")
print(f"Adjusted Weight Produced: {adjusted_weight_produced:.2f} kg")
print(f"\nFeed Consumed           : {feed_consumed:.2f} kg")
print(f"Expected Feed           : {expected_feed:.2f} kg")
print(f"Feed Variance           : {feed_variance:.2f} kg")

print(f"\nActual FCR             : {actual_fcr:.2f}")
print(f"Standard FCR           : {standard_fcr:.2f}")

print(f"\nWeight Variance        : {weight_variance:.2f} kg")

print("\nEXPECTED PERFORMANCE BASED ON FEED")
print("-" * 50)

print(f"Expected Weight From Feed : {expected_weight_from_feed:.2f} kg")
print(f"Actual Weight Produced    : {adjusted_weight_produced:.2f} kg")
if weight_difference >= 0:
    print(f"Weight Excess (+)         : {weight_difference:.2f} kg")
else:
    print(f"Weight Shortage (-)       : {weight_difference:.2f} kg")

print(f"\nExpected Feed For Weight  : {expected_feed_for_actual_weight:.2f} kg")
print(f"Actual Feed Consumed      : {feed_consumed:.2f} kg")

if feed_difference >= 0:
    print(f"Unexplained Feed Gain (+) : {feed_difference:.2f} kg")
else:
    print(f"Unexplained Feed Loss (-) : {feed_difference:.2f} kg")

# ==========================
# ASSESSMENT
# ==========================

print("\nASSESSMENT")
print("-" * 50)

issues = False

if actual_fcr > standard_fcr + 0.10:
    print("⚠ FCR is worse than standard")
    issues = True

if avg_live_weight < standard_weight_per_bird * 0.95:
    print("⚠ Average body weight below standard")
    issues = True

if feed_variance > expected_feed * 0.05:
    print("⚠ Feed consumption exceeds standard")
    issues = True

# Weight shortage
if weight_difference < -(expected_weight_from_feed * 0.05):
    print("\n⚠ WEIGHT SHORTAGE DETECTED")
    print("Actual weight produced is lower than expected from feed.")
    print("Possible causes:")
    print("- Disease challenge")
    print("- Poor feed quality")
    print("- Feed wastage")
    print("- Feed theft")
    print("- Environmental stress")
    issues = True

# Weight excess
elif weight_difference > (expected_weight_from_feed * 0.05):
    print("\n✅ WEIGHT EXCESS DETECTED")
    print("Birds produced more weight than expected from feed.")

# Feed loss
if feed_difference < -(expected_feed_for_actual_weight * 0.05):
    print("\n🚨 UNEXPLAINED FEED LOSS DETECTED")
    print("Feed consumed is higher than expected for the weight produced.")
    print("Possible causes:")
    print("- Feed theft")
    print("- Feed wastage/spillage")
    print("- Feed recording errors")
    print("- Poor feed conversion")
    print("- Disease challenge")
    issues = True

# Feed gain
elif feed_difference > (expected_feed_for_actual_weight * 0.05):
    print("\n✅ UNEXPLAINED FEED GAIN DETECTED")
    print("Birds achieved weight with less feed than expected.")

if not issues:
    print("\n✅ NO POSSIBILITY OF FEED THEFT DETECTED")
    print("Feed consumption, body weight and FCR are within acceptable limits.")