# lista_de_alunos.py-

students: List[Dict[str, object]] = [
    {"name": "Astrid", "age": 16.5, "nationality": "Brazilian"},
    {"name": "Yuki", "age": 15, "nationality": "Japanese"},
    {"name": "Daniel", "age": 17, "nationality": "Israeli"},
    {"name": "Oliver", "age": 19, "nationality": "British"},
    {"name": "Lucas", "age": 17, "nationality": "Spanish"},
]

def save_to_csv(path: str = "students.csv", data: List[Dict[str, object]] = None) -> None:
    """Save the students list to a CSV file (default: students.csv)."""
    if data is None:
        data = students
    fieldnames = ["name", "age", "nationality"]
    with open(path, "w", newline="", encoding="utf-8") as f:
        writer = csv.DictWriter(f, fieldnames=fieldnames)
        writer.writeheader()
        for row in data:
            writer.writerow({
                "name": row["name"],
                "age": row["age"],
                "nationality": row["nationality"],
            })

if __name__ == "__main__":
    # When run directly, save the CSV next to this script.
    save_to_csv()
    print("Saved students.csv")
