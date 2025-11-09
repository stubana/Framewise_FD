import pandas as pd
from pathlib import Path  # <--- make sure this is included

# Path to your confounds file
confound_file = Path("/BICNAS2/group-northoff/rsfMRI-FEOBV/sub-002/ses-002/func/sub-002_ses-002_task-rest_run-02_desc-confounds_timeseries.tsv")
confounds_df = pd.read_csv(confound_file, sep="\t")

# Check FD
if 'framewise_displacement' in confounds_df.columns:
    fd = confounds_df['framewise_displacement'].dropna()
    threshold = 0.5  # mm
    mean_fd = fd.mean()
    max_fd = fd.max()
    percent_over = (fd > threshold).mean() * 100
    print(f"Mean FD: {mean_fd:.3f} mm")
    print(f"Max FD: {max_fd:.3f} mm")
    print(f"% of frames > {threshold} mm: {percent_over:.1f}%")
else:
    print("No framewise_displacement column found in confounds file.")
