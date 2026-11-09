Welcome to the pathlib-using-Python wiki!
def see_all_files(folder):
    path = Path(folder)
    for item in path.iterdir():
        if item.is_file():
            print(item.name)

see_all_files("/Users/sajinak/Python Learning")