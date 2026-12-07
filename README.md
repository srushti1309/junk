
print("--- FLAJOLET-MARTIN ALGORITHM ---")

a = int(input("Enter multiplier 'a': "))
b = int(input("Enter constant 'b': "))
m = int(input("Enter modulo 'm': "))

stream = list(map(int, input("\nEnter stream elements separated by spaces: ").split()))

# Step 1: Hashing
hashed = [(a*x+b) % m or m for x in stream]

print("Original Stream :", stream)
print("Hashed Stream   :", hashed)
print()

# Step 2: Binary conversion
binary = [format(x, '04b') for x in hashed]

for h, v in zip(hashed, binary):
    print(f"Hash: {h:2d} -> Binary: {v}")
print()

# Step 3: Count trailing zeros
r_values = [len(v) - len(v.rstrip('0')) for v in binary]

for v, r in zip(binary, r_values):
    print(f"Binary: {v} -> r(a): {r}")
print()

# Step 4: Maximum trailing zeros
R = max(r_values)
print(f"R (Max r(a)): {R}\n")

# Step 5: Estimated unique elements
print("Estimated Unique Elements (2^R) :", 2**R)




