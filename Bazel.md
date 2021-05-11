#普通命令：bazel build //optimization/emnist:centralized_emnist
此时的WORKSPACE跟optimization是同一级，BUILD跟centralized_emnist同一级

#提供的示例命令：bazel run main:federated_trainer -- --task=emnist_cr --total_rounds=100 --client_optimizer=sgd --client_learning_rate=0.1 --client_batch_size=20 --server_optimizer=sgd --server_learning_rate=1.0 --clients_per_round=10 --client_epochs_per_round=1 --experiment_name=emnist_fedavg_experiment