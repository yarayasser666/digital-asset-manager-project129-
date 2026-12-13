#include <iostream>
#include <string>
#include <limits>
#include <cstdlib>

using namespace std;


struct DigitalAsset {
    int assetId;
    string assetName;
    string category;
    string currentVersion;
    double fileSizeMB;
    string lastAuthor;
};

struct UpdateRequest {
    int requestId;
    int assetId;
    string assetName;
    string proposedVersion;
    double newFileSizeMB;
    string requestedBy;
    string changeNote;
};

struct AssetVersionSnapshot {
    int assetId;
    string assetName;
    string previousVersion;
    double previousFileSizeMB;
    string previousAuthor;
};



struct AssetNode {
    DigitalAsset data;
    AssetNode* next;
};

class AssetList {
private:
    AssetNode* head;
    int count;

public:
    AssetList() {
        head = NULL;
        count = 0;
    }

    ~AssetList() {
        AssetNode* current = head;
        while (current != NULL) {
            AssetNode* nextNode = current->next;
            delete current;
            current = nextNode;
        }
    }

    bool isEmpty() {
        return head == NULL;
    }

    int size() {
        return count;
    }

    AssetNode* searchById(int assetId) {
        AssetNode* current = head;
        while (current != NULL) {
            if (current->data.assetId == assetId) {
                return current;
            }
            current = current->next;
        }
        return NULL;
    }

    bool insertAsset(DigitalAsset asset) {
        if (searchById(asset.assetId) != NULL) {
            return false;
        }
        AssetNode* newNode = new AssetNode;
        newNode->data = asset;
        newNode->next = NULL;

        if (head == NULL) {
            head = newNode;
        }
        else {
            AssetNode* temp = head;
            while (temp->next != NULL) {
                temp = temp->next;
            }
            temp->next = newNode;
        }
        count++;
        return true;
    }

    bool updateAssetMetadata(int assetId, string newName, string newCategory) {
        AssetNode* node = searchById(assetId);
        if (node == NULL) {
            return false;
        }
        node->data.assetName = newName;
        node->data.category = newCategory;
        return true;
    }

    bool updateAssetVersionState(int assetId, string version, double fileSizeMB, string author) {
        AssetNode* node = searchById(assetId);
        if (node == NULL) {
            return false;
        }
        node->data.currentVersion = version;
        node->data.fileSizeMB = fileSizeMB;
        node->data.lastAuthor = author;
        return true;
    }

    bool deleteAsset(int assetId) {
        if (head == NULL) {
            return false;
        }
        if (head->data.assetId == assetId) {
            AssetNode* temp = head;
            head = head->next;
            delete temp;
            count--;
            return true;
        }
        AssetNode* current = head;
        AssetNode* prev = NULL;
        while (current != NULL && current->data.assetId != assetId) {
            prev = current;
            current = current->next;
        }
        if (current == NULL) {
            return false;
        }
        prev->next = current->next;
        delete current;
        count--;
        return true;
    }

    void sortByFileSize() {
        if (head == NULL) {
            return;
        }
        AssetNode* end = NULL;
        bool swapped;
        do {
            swapped = false;
            AssetNode* current = head;
            while (current->next != end) {
                if (current->data.fileSizeMB > current->next->data.fileSizeMB) {
                    DigitalAsset temp = current->data;
                    current->data = current->next->data;
                    current->next->data = temp;
                    swapped = true;
                }
                current = current->next;
            }
            end = current;
        } while (swapped);
    }

    void display() {
        if (isEmpty()) {
            cout << "No digital asset records found in the repository." << endl;
            return;
        }
        cout << "\n--- Digital Asset Records (Linked List - " << count << " assets) ---" << endl;
        AssetNode* temp = head;
        while (temp != NULL) {
            cout << "ID: " << temp->data.assetId
                << " | Name: " << temp->data.assetName
                << " | Category: " << temp->data.category
                << " | Version: " << temp->data.currentVersion
                << " | Size: " << temp->data.fileSizeMB << " MB"
                << " | Author: " << temp->data.lastAuthor << endl;
            temp = temp->next;
        }
    }
};

// ==================== BINARY SEARCH TREE ====================

struct BSTNode {
    DigitalAsset data;
    BSTNode* left;
    BSTNode* right;
};

class AssetBST {
private:
    BSTNode* root;
    int count;

    BSTNode* insertRec(BSTNode* node, DigitalAsset asset, bool& inserted) {
        if (node == NULL) {
            BSTNode* newNode = new BSTNode;
            newNode->data = asset;
            newNode->left = NULL;
            newNode->right = NULL;
            inserted = true;
            count++;
            return newNode;
        }
        if (asset.assetId < node->data.assetId) {
            node->left = insertRec(node->left, asset, inserted);
        }
        else if (asset.assetId > node->data.assetId) {
            node->right = insertRec(node->right, asset, inserted);
        }
        else {
            inserted = false;
        }
        return node;
    }

    BSTNode* searchRec(BSTNode* node, int assetId) {
        if (node == NULL || node->data.assetId == assetId) {
            return node;
        }
        if (assetId < node->data.assetId) {
            return searchRec(node->left, assetId);
        }
        return searchRec(node->right, assetId);
    }

    BSTNode* findMin(BSTNode* node) {
        while (node != NULL && node->left != NULL) {
            node = node->left;
        }
        return node;
    }

    BSTNode* deleteRec(BSTNode* node, int assetId, bool& deleted) {
        if (node == NULL) {
            return NULL;
        }
        if (assetId < node->data.assetId) {
            node->left = deleteRec(node->left, assetId, deleted);
        }
        else if (assetId > node->data.assetId) {
            node->right = deleteRec(node->right, assetId, deleted);
        }
        else {
            deleted = true;
            count--;
            if (node->left == NULL && node->right == NULL) {
                delete node;
                return NULL;
            }
            else if (node->left == NULL) {
                BSTNode* temp = node->right;
                delete node;
                return temp;
            }
            else if (node->right == NULL) {
                BSTNode* temp = node->left;
                delete node;
                return temp;
            }
            else {
                BSTNode* successor = findMin(node->right);
                node->data = successor->data;
                bool dummy = false;
                count++;
                node->right = deleteRec(node->right, successor->data.assetId, dummy);
            }
        }
        return node;
    }

    void inorderRec(BSTNode* node) {
        if (node == NULL) {
            return;
        }
        inorderRec(node->left);
        cout << "Asset #" << node->data.assetId
            << " | Name: " << node->data.assetName
            << " | Category: " << node->data.category
            << " | Version: " << node->data.currentVersion
            << " | Size: " << node->data.fileSizeMB << " MB"
            << " | Author: " << node->data.lastAuthor << endl;
        inorderRec(node->right);
    }

    void preorderRec(BSTNode* node) {
        if (node == NULL) {
            return;
        }
        cout << "Asset #" << node->data.assetId
            << " [" << node->data.currentVersion << "] - "
            << node->data.assetName << endl;
        preorderRec(node->left);
        preorderRec(node->right);
    }

    void destroyRec(BSTNode* node) {
        if (node == NULL) {
            return;
        }
        destroyRec(node->left);
        destroyRec(node->right);
        delete node;
    }

public:
    AssetBST() {
        root = NULL;
        count = 0;
    }

    ~AssetBST() {
        destroyRec(root);
    }

    bool isEmpty() {
        return root == NULL;
    }

    int size() {
        return count;
    }

    bool insertAsset(DigitalAsset asset) {
        bool inserted = false;
        root = insertRec(root, asset, inserted);
        return inserted;
    }

    BSTNode* searchAsset(int assetId) {
        return searchRec(root, assetId);
    }

    bool deleteAsset(int assetId) {
        bool deleted = false;
        root = deleteRec(root, assetId, deleted);
        return deleted;
    }

    void displayInorder() {
        if (isEmpty()) {
            cout << "No assets indexed in the BST." << endl;
            return;
        }
        cout << "\n--- Assets Sorted by ID (BST Inorder Traversal - " << count << " total) ---" << endl;
        inorderRec(root);
    }

    void displayPreorder() {
        if (isEmpty()) {
            cout << "No assets indexed in the BST." << endl;
            return;
        }
        cout << "\n--- Asset Index Structure (BST Preorder Traversal) ---" << endl;
        preorderRec(root);
    }
};


const int MAX_REQUEST_QUEUE = 100;

class UpdateRequestQueue {
private:
    UpdateRequest arr[MAX_REQUEST_QUEUE];
    int frontIdx;
    int rearIdx;

public:
    UpdateRequestQueue() {
        frontIdx = -1;
        rearIdx = -1;
    }

    bool isEmpty() {
        return (frontIdx == -1 || frontIdx > rearIdx);
    }

    bool isFull() {
        return size() == MAX_REQUEST_QUEUE;
    }

    int size() {
        if (isEmpty()) {
            return 0;
        }
        return (rearIdx - frontIdx + 1);
    }

    bool enqueue(UpdateRequest req) {
        if (isFull()) {
            return false;
        }
        if (isEmpty()) {
            frontIdx = 0;
            rearIdx = -1;
        }
        else if (rearIdx == MAX_REQUEST_QUEUE - 1) {
            int n = size();
            for (int i = 0; i < n; i++) {
                arr[i] = arr[frontIdx + i];
            }
            frontIdx = 0;
            rearIdx = n - 1;
        }
        rearIdx++;
        arr[rearIdx] = req;
        return true;
    }

    bool dequeue(UpdateRequest& removedReq) {
        if (isEmpty()) {
            return false;
        }
        removedReq = arr[frontIdx];
        frontIdx++;
        if (frontIdx > rearIdx) {
            frontIdx = -1;
            rearIdx = -1;
        }
        return true;
    }

    bool front(UpdateRequest& frontReq) {
        if (isEmpty()) {
            return false;
        }
        frontReq = arr[frontIdx];
        return true;
    }

    void updateAssetNameInQueue(int assetId, string newName) {
        if (isEmpty()) {
            return;
        }
        for (int i = frontIdx; i <= rearIdx; i++) {
            if (arr[i].assetId == assetId) {
                arr[i].assetName = newName;
            }
        }
    }

    int removeRequestsByAssetId(int assetId) {
        if (isEmpty()) {
            return 0;
        }
        int removedCount = 0;
        int writeIdx = frontIdx;
        for (int readIdx = frontIdx; readIdx <= rearIdx; readIdx++) {
            if (arr[readIdx].assetId == assetId) {
                removedCount++;
            }
            else {
                arr[writeIdx] = arr[readIdx];
                writeIdx++;
            }
        }
        rearIdx = writeIdx - 1;
        if (frontIdx > rearIdx) {
            frontIdx = -1;
            rearIdx = -1;
        }
        return removedCount;
    }

    void display() {
        if (isEmpty()) {
            cout << "Pending update request queue is empty." << endl;
            return;
        }
        cout << "\n--- Pending Asset Update Requests (FIFO Queue - " << size() << " requests) ---" << endl;
        for (int i = frontIdx; i <= rearIdx; i++) {
            cout << "Req #" << arr[i].requestId
                << " | Asset #" << arr[i].assetId << " (" << arr[i].assetName << ")"
                << " | Target Ver: " << arr[i].proposedVersion
                << " | New Size: " << arr[i].newFileSizeMB << " MB"
                << " | By: " << arr[i].requestedBy
                << " | Note: " << arr[i].changeNote << endl;
        }
    }
};



struct VersionNode {
    AssetVersionSnapshot data;
    VersionNode* next;
};

class VersionRollbackStack {
private:
    VersionNode* topNode;
    int count;

public:
    VersionRollbackStack() {
        topNode = NULL;
        count = 0;
    }

    ~VersionRollbackStack() {
        while (!isEmpty()) {
            AssetVersionSnapshot temp;
            pop(temp);
        }
    }

    bool isEmpty() {
        return topNode == NULL;
    }

    int size() {
        return count;
    }

    void push(AssetVersionSnapshot snap) {
        VersionNode* newNode = new VersionNode;
        newNode->data = snap;
        newNode->next = topNode;
        topNode = newNode;
        count++;
    }

    bool pop(AssetVersionSnapshot& poppedSnap) {
        if (isEmpty()) {
            return false;
        }
        VersionNode* temp = topNode;
        poppedSnap = topNode->data;
        topNode = topNode->next;
        delete temp;
        count--;
        return true;
    }

    bool peek(AssetVersionSnapshot& topSnap) {
        if (isEmpty()) {
            return false;
        }
        topSnap = topNode->data;
        return true;
    }

    void display() {
        if (isEmpty()) {
            cout << "Version rollback stack is empty." << endl;
            return;
        }
        cout << "\n--- Previous Asset Versions Stack (LIFO - " << count << " snapshots) ---" << endl;
        VersionNode* ptr = topNode;
        while (ptr != NULL) {
            cout << "Asset #" << ptr->data.assetId << " (" << ptr->data.assetName << ")"
                << " | Saved Ver: " << ptr->data.previousVersion
                << " | Saved Size: " << ptr->data.previousFileSizeMB << " MB"
                << " | Author: " << ptr->data.previousAuthor << endl;
            ptr = ptr->next;
        }
    }
};


int readValidInt(string prompt) {
    int value;
    while (true) {
        cout << prompt;
        if (cin >> value) {
            cin.ignore(numeric_limits<streamsize>::max(), '\n');
            return value;
        }
        if (cin.eof()) exit(0);
        cout << "Invalid input. Please enter a valid integer." << endl;
        cin.clear();
        cin.ignore(numeric_limits<streamsize>::max(), '\n');
    }
}

double readValidDouble(string prompt) {
    double value;
    while (true) {
        cout << prompt;
        if (cin >> value && value > 0) {
            cin.ignore(numeric_limits<streamsize>::max(), '\n');
            return value;
        }
        if (cin.eof()) exit(0);
        cout << "Invalid input. Please enter a positive number." << endl;
        cin.clear();
        cin.ignore(numeric_limits<streamsize>::max(), '\n');
    }
}

string readLineText(string prompt) {
    string text;
    while (true) {
        cout << prompt;
        getline(cin, text);
        if (!text.empty()) {
            return text;
        }
        if (cin.eof()) exit(0);
        cout << "Input cannot be empty." << endl;
    }
}

void seedInitialAssets(AssetList& repo, AssetBST& index) {
    DigitalAsset a1 = { 104, "MainLogo_Vector.svg", "Brand Identity", "v1.0", 2.4, "Omar Wael" };
    DigitalAsset a2 = { 101, "HeroBanner_4K.png", "Marketing Graphics", "v1.2", 18.5, "Yara Yasser" };
    DigitalAsset a3 = { 108, "CharacterRig_Base.fbx", "3D Model", "v2.0", 64.0, "Yousef Kenawi" };
    DigitalAsset a4 = { 102, "UI_IconPack.fig", "Interface Design", "v1.1", 9.8, "Omar Hossam" };

    repo.insertAsset(a1);
    index.insertAsset(a1);

    repo.insertAsset(a2);
    index.insertAsset(a2);

    repo.insertAsset(a3);
    index.insertAsset(a3);

    repo.insertAsset(a4);
    index.insertAsset(a4);
}

void removeSnapshots(VersionRollbackStack& stack, int assetId) {
    VersionRollbackStack temp;
    AssetVersionSnapshot s;
    while (stack.pop(s)) {
        if (s.assetId != assetId) temp.push(s);
    }
    while (temp.pop(s)) stack.push(s);
}

int main() {
    AssetList assetRecords;
    UpdateRequestQueue updateQueue;
    VersionRollbackStack rollbackStack;
    AssetBST assetIndex;

    seedInitialAssets(assetRecords, assetIndex);
    int nextRequestId = 5001;

    int choice;
    do {
        cout << "\n================================================" << endl;
        cout << "      DIGITAL ASSET VERSION MANAGER SYSTEM" << endl;
        cout << "================================================" << endl;
        cout << "1.  Display All Digital Asset Records (Linked List)" << endl;
        cout << "2.  Register New Digital Asset (Linked List + BST)" << endl;
        cout << "3.  Update Asset Name & Category (Linked List + BST)" << endl;
        cout << "4.  Delete Digital Asset (List + BST + Queue Sync)" << endl;
        cout << "5.  Sort Asset Records by File Size (Bubble Sort)" << endl;
        cout << "6.  Submit Asset Update Request (BST Check + Enqueue)" << endl;
        cout << "7.  View Pending Asset Update Requests (Queue)" << endl;
        cout << "8.  Approve & Apply Next Update (Dequeue + Push + Sync)" << endl;
        cout << "9.  Rollback Asset to Previous Version (Stack Pop + Sync)" << endl;
        cout << "10. View Previous Asset Versions History (Stack)" << endl;
        cout << "11. Fast Asset Lookup by ID (BST Search)" << endl;
        cout << "12. Display Assets by ID (BST Inorder & Preorder)" << endl;
        cout << "13. Reject / Discard Next Pending Update Request (Dequeue)" << endl;
        cout << "14. System Status Summary" << endl;
        cout << "0.  Exit" << endl;
        cout << "================================================" << endl;

        choice = readValidInt("Enter your choice: ");

        switch (choice) {
        case 1: {
            assetRecords.display();
            break;
        }
        case 2: {
            int id = readValidInt("Enter unique Asset ID: ");
            if (assetIndex.searchAsset(id) != NULL) {
                cout << "Error: Asset ID already exists. Duplicate IDs are not allowed." << endl;
                break;
            }
            string name = readLineText("Enter Asset File Name: ");
            string category = readLineText("Enter Asset Category: ");
            string version = readLineText("Enter Initial Version Tag (e.g., v1.0): ");
            double sizeMB = readValidDouble("Enter File Size (MB): ");
            string author = readLineText("Enter Author Name: ");

            DigitalAsset asset = { id, name, category, version, sizeMB, author };
            assetRecords.insertAsset(asset);
            assetIndex.insertAsset(asset);
            cout << "Asset #" << id << " (" << name << ") registered in Linked List and BST." << endl;
            break;
        }
        case 3: {
            int id = readValidInt("Enter Asset ID to update metadata: ");
            BSTNode* bstNode = assetIndex.searchAsset(id);
            if (bstNode == NULL) {
                cout << "Error: Asset ID not found." << endl;
                break;
            }
            string newName = readLineText("Enter updated Asset Name: ");
            string newCategory = readLineText("Enter updated Asset Category: ");

            assetRecords.updateAssetMetadata(id, newName, newCategory);
            bstNode->data.assetName = newName;
            bstNode->data.category = newCategory;
            updateQueue.updateAssetNameInQueue(id, newName);

            cout << "Asset #" << id << " metadata updated across Linked List, BST, and Queue." << endl;
            break;
        }
        case 4: {
            int id = readValidInt("Enter Asset ID to delete: ");
            BSTNode* bstNode = assetIndex.searchAsset(id);
            if (bstNode == NULL) {
                cout << "Error: Asset ID not found." << endl;
                break;
            }
            assetRecords.deleteAsset(id);
            assetIndex.deleteAsset(id);
            int cancelled = updateQueue.removeRequestsByAssetId(id);
            removeSnapshots(rollbackStack, id);
            cout << "Asset #" << id << " deleted from Linked List and BST ("
                << cancelled << " pending update request(s) removed)." << endl;
            break;
        }
        case 5: {
            if (assetRecords.isEmpty()) {
                cout << "Asset repository is empty. Nothing to sort." << endl;
            }
            else {
                assetRecords.sortByFileSize();
                cout << "Asset records sorted by file size (ascending)." << endl;
                assetRecords.display();
            }
            break;
        }
        case 6: {
            if (assetIndex.isEmpty()) {
                cout << "Error: No assets registered in the system." << endl;
                break;
            }
            if (updateQueue.isFull()) {
                cout << "Error: Pending update request queue is full." << endl;
                break;
            }
            int id = readValidInt("Enter target Asset ID for update request: ");
            BSTNode* bstNode = assetIndex.searchAsset(id);
            if (bstNode == NULL) {
                cout << "Error: Asset ID not found in BST index." << endl;
                break;
            }
            cout << "Target Asset: " << bstNode->data.assetName
                << " (Current Version: " << bstNode->data.currentVersion << ")" << endl;

            string propVer = readLineText("Enter Proposed New Version Tag (e.g., v1.3): ");
            double newSize = readValidDouble("Enter New File Size (MB): ");
            string requester = readLineText("Enter Contributor Name: ");
            string note = readLineText("Enter Change Description: ");

            UpdateRequest req;
            req.requestId = nextRequestId++;
            req.assetId = id;
            req.assetName = bstNode->data.assetName;
            req.proposedVersion = propVer;
            req.newFileSizeMB = newSize;
            req.requestedBy = requester;
            req.changeNote = note;

            updateQueue.enqueue(req);
            cout << "Update Request #" << req.requestId << " for Asset #" << id
                << " added to FIFO Queue." << endl;
            break;
        }
        case 7: {
            updateQueue.display();
            break;
        }
        case 8: {
            UpdateRequest nextReq;
            if (!updateQueue.dequeue(nextReq)) {
                cout << "Queue Underflow: No pending asset update requests to approve." << endl;
                break;
            }
            BSTNode* bstNode = assetIndex.searchAsset(nextReq.assetId);
            if (bstNode == NULL) {
                cout << "Notice: Target Asset #" << nextReq.assetId
                    << " was deleted; request #" << nextReq.requestId << " skipped." << endl;
                break;
            }

            AssetVersionSnapshot backup;
            backup.assetId = bstNode->data.assetId;
            backup.assetName = bstNode->data.assetName;
            backup.previousVersion = bstNode->data.currentVersion;
            backup.previousFileSizeMB = bstNode->data.fileSizeMB;
            backup.previousAuthor = bstNode->data.lastAuthor;
            rollbackStack.push(backup);

            bstNode->data.currentVersion = nextReq.proposedVersion;
            bstNode->data.fileSizeMB = nextReq.newFileSizeMB;
            bstNode->data.lastAuthor = nextReq.requestedBy;
            assetRecords.updateAssetVersionState(
                nextReq.assetId,
                nextReq.proposedVersion,
                nextReq.newFileSizeMB,
                nextReq.requestedBy
            );

            cout << "Approved Request #" << nextReq.requestId << ": Asset #" << nextReq.assetId
                << " updated to " << nextReq.proposedVersion
                << ". Previous version (" << backup.previousVersion << ") pushed to Rollback Stack." << endl;
            break;
        }
        case 9: {
            AssetVersionSnapshot snap;
            if (!rollbackStack.pop(snap)) {
                cout << "Stack Underflow: No previous asset versions available for rollback." << endl;
                break;
            }
            BSTNode* bstNode = assetIndex.searchAsset(snap.assetId);
            if (bstNode == NULL) {
                cout << "Notice: Asset #" << snap.assetId
                    << " no longer exists in the repository; rollback discarded." << endl;
                break;
            }

            bstNode->data.currentVersion = snap.previousVersion;
            bstNode->data.fileSizeMB = snap.previousFileSizeMB;
            bstNode->data.lastAuthor = snap.previousAuthor;
            assetRecords.updateAssetVersionState(
                snap.assetId,
                snap.previousVersion,
                snap.previousFileSizeMB,
                snap.previousAuthor
            );

            cout << "Rollback complete: Asset #" << snap.assetId << " (" << bstNode->data.assetName
                << ") restored to version " << snap.previousVersion
                << " (" << snap.previousFileSizeMB << " MB)." << endl;
            break;
        }
        case 10: {
            AssetVersionSnapshot topSnap;
            if (rollbackStack.peek(topSnap)) {
                cout << "\n[Top of Rollback Stack] Asset #" << topSnap.assetId
                    << " (" << topSnap.assetName << ") -> Version "
                    << topSnap.previousVersion << endl;
            }
            rollbackStack.display();
            break;
        }
        case 11: {
            int id = readValidInt("Enter Asset ID to search: ");
            BSTNode* bstNode = assetIndex.searchAsset(id);
            if (bstNode == NULL) {
                cout << "Asset #" << id << " not found in the system." << endl;
            }
            else {
                cout << "\n--- Asset Details (BST Lookup) ---" << endl;
                cout << "Asset ID   : " << bstNode->data.assetId << endl;
                cout << "Asset Name : " << bstNode->data.assetName << endl;
                cout << "Category   : " << bstNode->data.category << endl;
                cout << "Version    : " << bstNode->data.currentVersion << endl;
                cout << "File Size  : " << bstNode->data.fileSizeMB << " MB" << endl;
                cout << "Last Author: " << bstNode->data.lastAuthor << endl;
            }
            break;
        }
        case 12: {
            assetIndex.displayInorder();
            assetIndex.displayPreorder();
            break;
        }
        case 13: {
            UpdateRequest rejectedReq;
            if (!updateQueue.dequeue(rejectedReq)) {
                cout << "Queue Underflow: No pending update requests to reject." << endl;
            }
            else {
                cout << "Rejected & removed Request #" << rejectedReq.requestId
                    << " for Asset #" << rejectedReq.assetId << "." << endl;
            }
            break;
        }
        case 14: {
            cout << "\n--- System Status Summary ---" << endl;
            cout << "Asset Records (Linked List)     : " << assetRecords.size() << endl;
            cout << "Pending Update Requests (Queue) : " << updateQueue.size() << endl;
            cout << "Rollback Snapshots (Stack)      : " << rollbackStack.size() << endl;
            cout << "Indexed Assets (BST)            : " << assetIndex.size() << endl;
            break;
        }
        case 0: {
            cout << "Exiting Digital Asset Version Manager. Goodbye!" << endl;
            break;
        }
        default: {
            cout << "Invalid choice. Please select a valid option from the menu." << endl;
        }
        }
    } while (choice != 0);

    return 0;
}
